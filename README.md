# mushline

English | [한국어](README.ko.md)

A monitoring board for parallel AI agents, meant to stay docked in a narrow (277px) sidebar.
Top: message stream. Bottom: agent status. Single Bun server (Bun + SSE), no build, zero npm dependencies.
Read-only except click-to-focus (cmux focus commands). Requires Bun ≥ 1.3 and the hcom CLI;
it shells out to hcom/cmux subprocesses for polling and focus.

<img src="assets/screenshot.png" alt="mushline board: message log on top, agents grouped below" width="360">

## Requirements

- [Bun](https://bun.sh) ≥ 1.3
- [hcom](https://github.com/aannoo/hcom) — the multi-agent communication layer mushline reads from.
  Install first:

```bash
brew install aannoo/hcom/hcom
```

- `cmux` (optional): workspace-group grouping and name-click focus.
  Without it, grouping falls back to directories and focus is unavailable.
- `sqlite3` CLI (only to seed the demo database below).

## Install & run

```bash
git clone https://github.com/chictimin/mushline.git
cd mushline
bun run src/server.ts
```

Then open <http://127.0.0.1:7377> in a browser. Stop the server with `Ctrl+C`.
To update, run `git pull`, restart the server and reload the page.

The server polls the local hcom state (`~/.hcom/hcom.db`, read-only) and the `hcom` CLI.
Without the `hcom` CLI the board still renders from DB instances (CLI failure falls back to the DB);
use the demo below for a screen-only check.

### Demo without hcom

```bash
rm -f /tmp/mushline-fixture.db
sqlite3 /tmp/mushline-fixture.db < fixtures/hcom-min.sql
HCOM_BIN=/nonexistent bun run src/server.ts --db-path /tmp/mushline-fixture.db
```

`HCOM_BIN=/nonexistent` keeps your real agents off the demo board when hcom is installed.
Stop a board that is already running first: the port is fixed.

Delete the temp DB before re-seeding: re-running the `sqlite3` import on the same file duplicates seed rows.

| Flag / env | Default | Purpose |
|---|---|---|
| `--db-path` / `HCOM_DB` | `~/.hcom/hcom.db` | Point at a database copy |
| `HCOM_BIN` | `hcom` | Path to the hcom CLI |
| `CMUX_BIN` | `cmux` | Optional. Groups agents by cmux workspace group (falls back to directory); also provides name-click focus. Without it names are dimmed and `/focus` returns `no_cmux` |

## Terminal support

| Feature | cmux | Other hcom terminals (kitty, WezTerm, tmux, …) | No terminal link (demo DB) |
|---|---|---|---|
| Message stream + agent status | Yes | Yes | Yes (DB rows only) |
| Workspace group filter | cmux workspace group names | Directory fallback | Directory fallback |
| Group sections · blocked lead · collapse | Yes (browser UI state) | Yes | Yes |
| Name click → terminal focus | Yes. `cmuxtab` agents land on their exact tab, `cmux` preset agents on their workspace's focused pane | No (names dimmed) | No |

Terminal focus for other backends (WezTerm backend, Windows Terminal — no list API) is not supported yet.

## Startup history

On launch mushline seeds its buffers from the hcom DB instead of replaying everything:

- **Activity** (Timeline tab, per-agent history): only agents that are currently alive, newest 200.
- **Messages** (Log tab): any message that involves a live agent (sender, `delivered_to` or mentions)
  **or** was sent within the last 24 hours, newest 200.

Events that arrive after startup are streamed as usual. Rendering is batched to one pass per frame.

## Workspace group filter

The select next to the **Agents** header narrows the whole board to one group:
the agent list, the Log tab and the Timeline tab all follow it. The choice is remembered per browser.

- Agents launched in a **cmux workspace group** are grouped by that group's name
  (the `cmuxtab` preset stores the cmux **surface** UUID in hcom's `launch_context.pane_id`,
  while the `cmux` preset stores the workspace UUID; both forms are resolved through
  `cmux --id-format both tree --all --json` workspaces and their `panes[].surfaces[].id`).
  A surface shared by workspaces in different groups is treated as a shared dock
  and falls back to directory grouping.
  Groups from every open cmux window are read. If a cmux query fails, the last known grouping stays.
- Agents outside a cmux group, or not running in cmux, are grouped by their working directory.
- Each agent card shows its working directory (`~`-shortened), hidden in Compact view.
- A message is shown when its sender or any recipient is in the selected group.
  Broadcasts (no recipients) are shown in every group.
- Agents whose group is unknown (e.g. history from before mushline started) appear only under **All**.

## Agent list

The header reads **Agents (19)**, or **Agents (5/19)** while a group is selected.
The gear button at the right end of the header opens the list settings:

- **Sort** (default on): blocked → pinned → active → listening → unknown → inactive,
  latest status change first within each, so an agent keeps its place while its status stays the same.
  Off keeps the server order with blocked and pinned on top.
  Reordering inside a section waits up to 1.5 s after you move the pointer or press a key in the list.
  New and removed agents, group changes and blocked agents show at once.
- **Compact** (default off): hides directory, description and history lines.
- **Clear pins**: shown while any agent is pinned.

Each card shows its tool as a single-color icon (hover for the name; unknown tools keep a two-letter code).
Agents running without a terminal carry a `headless` badge.

The pin button on each card keeps that agent near the top and highlights its name
as sender or recipient in the Log tab. Settings and pins are remembered per browser
and stay in sync across open tabs. A pin stays when its agent stops, so a resumed agent is still pinned.

Clicking (or Enter/Space on) an agent's name focuses its cmux terminal
(`focus-window` → `select-workspace` → `focus-pane`, plus `reorder-surface --focus`
only when the target pane holds 2+ surfaces; neighbour `--after`/`--before`, never `--index`).
Tab order is re-verified afterwards; `order_changed` is reported if it moved.
Focus needs `focusable=true` (pane_id seen in the last cmux tree; stale mappings retry once).
An already-active tab costs zero cmux commands; concurrent clicks queue (503 `busy` past 10s).
Failures show a short reason on the card for 2.5s
(`no_cmux`, `not_in_cmux`, `step:<stage>`, `not_selected`, `order_changed`, `busy`).
Agents on the `cmux` preset focus their workspace's focused pane, not a specific tab.
Dimmed names (not running in cmux, or headless) do nothing.

With All selected and two or more groups, the list splits into labeled sections —
blocked agents first with no header, then groups A–Z with Ungrouped last.
Pinned agents stay at the top of their own group section (Sort ON: pinned first,
then rank; Sort OFF: pinned first, then server order).
Blocked cards keep their style and show their group next to the name;
pinned cards carry no group label. Blocked cards scroll with the list in this mode.
Group headers are color bands (deterministic per-group color, Ungrouped gray) and collapse on click or Enter/Space, remembering the folded state per browser; a folded header shows one summary status icon.
Sections need All + two or more groups (Ungrouped counts); with no blocked agents
there is no lead row, and a filtered or single-group view stays a plain list.
A pinned card in a folded group is hidden.

## Notes

- **Mostly read-only.** The hcom DB is opened read-only (`mode=ro`, `readonly: true`);
  only a name click runs cmux focus commands. `/focus` accepts Host `127.0.0.1:7377`
  or `localhost:7377` only, checks Origin when present (absent Origin without cross-site
  `Sec-Fetch-Site` is allowed for local curl), and caps the body at 1024 bytes.
  Test against a copy, not the live DB.
- **Why `reorder-surface`.** cmux had no command that only selects a surface (measured with 0.64.25),
  so focus reorders the surface to where it already is.
- **Fixed port.** `http://127.0.0.1:7377`, no auto-discovery — exits if occupied.
- **Terminal endpoint.** `GET /term/:name?n=20` returns recent terminal lines as JSON
  (404 `not_found`, 503 `unavailable`). No UI caller yet.
- License: MIT.

## Changelog

### v0.1.0 (2026-12-30)

First tagged release.

**Headless badge, tool icons**

- Agents started with `--headless` carry a `headless` badge (new `Agent.headless`) and are never focusable.
- Tool codes (CC, OC, CX, ...) became single-color icons for the 15 tools hcom supports.
  Sources and licenses: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).

**List sync**

- Pins, order and groups no longer drift: a click on a name no longer freezes the order,
  and structural changes (new or removed agents, group moves, blocked) apply even while reordering waits.
- Within a status, agents are ordered by when that status began (new `Agent.statusSince`), not by last activity.
- Pins survive an agent leaving the list, and pins, folded groups, Sort and Compact sync across tabs.
- A group whose only agent is blocked still counts for section mode, so the sections stay in place.
- hcom status events refresh the agent list right away instead of waiting for the 2 s poll.
- Failed cmux or hcom queries keep the last good groups and agents; slow queries can no longer overwrite newer ones.
- Groups are read from every cmux window.
- A hung hcom or cmux command can no longer stall the board, and none is left running after shutdown.
- Moving a card keeps the list's scroll position.

**Demo**

- The demo database opens again; its WAL mode left the demo board empty.

### 2026-10-07 (Attention header removed)

- The Attention header band is gone: blocked agents lead the list with no header,
  keeping their card style and group label. Group bands and collapse unchanged.

### 2026-10-07 (Attention blocked-only)

- Attention holds blocked agents only. Pinned agents stay at the top of
  their own group section (Sort OFF included) and carry no group label;
  a pinned card in a folded group stays hidden.

### 2026-10-07 (group header bands + collapse)

- Section headers became full-width color bands with a 3px group-color bar
  (deterministic per-group color, Ungrouped gray, Attention warning tone).
  Group headers collapse on click or Enter/Space, remember the folded state
  per browser and show one summary status icon while folded; Attention never folds.

### 2026-10-07 (agent group sections)

- With All selected and two or more groups, the agent list splits into labeled
  sections: Attention (blocked or pinned) first, then groups A–Z, Ungrouped last.
  Attention cards carry their group label next to the name; blocked cards are not
  sticky in section mode. Headers show `<label> · <count>`.

### 2026-10-07 (terminal focus)

- Clicking an agent's name focuses its cmux terminal (`POST /focus` with the agent
  name; the server resolves window/workspace/pane/surface from a fresh
  `cmux tree`, runs `focus-window` → `select-workspace` → `focus-pane` →
  `reorder-surface --focus` only when the target pane holds 2+ surfaces,
  with neighbour `--after`/`--before`, never `--index`, then re-reads the tree to confirm).
  Tab order is re-verified afterwards (`order_changed` if it moved).
  Agents not running in cmux show a dimmed name that does nothing; failures show a
  short reason on the card. Local-only: Host/Origin checks on `127.0.0.1`.
  Measured with cmux 0.64.25, which has no pure surface-select command
  (hence the `reorder-surface` no-op usage).

### 2026-10-07

- Group detection follows surface UUIDs (`cmux --id-format both tree --all --json`);
  shared dock surfaces across groups fall back to directory.
  Groups are per cmux window: only the window the server was started from is visible.
  Agents spawned as tabs (`cmuxtab` preset) now join their workspace group in the filter.
- Activity sort (default on), Compact view and Clear pins, behind a gear button in the Agents header.
  Cards are updated in place; pointer or focus inside the list pauses auto-reorder only.
- Pin button (pushpin icon) on each card: pinned agents rank right after blocked
  and their names are highlighted in the Log tab.
- Agent count moved next to the title (`Agents (19)` / `Agents (5/19)`).
  The group select drops its counts, fills the free header width and truncates long names
  (full name on hover).
- Log rows that arrive while the Timeline tab is open are measured on return to Log.
- Demo without hcom no longer crashes: `fixtures/hcom-min.sql` gains `launch_context`,
  and a failing DB fallback keeps the last agent list instead of exiting.
- Test helpers: `fixtures/fake-cmux.sh` + `fixtures/fake-hcom.sh` with
  `fixtures/cmux-case-{match,shared}-{tree,group}.json`
  (`FAKE_CMUX_CASE=match|shared|fail`, `FAKE_HCOM_AGENTS`, `FAKE_CMUX_DIR`).

### 2026-09-29

- Startup seeding limited to live agents (activity) and live-agent-or-last-24h (messages).
- Workspace group filter in the Agents header — cmux workspace groups, directory fallback.
  Applies to agents, Log and Timeline. Agent cards show the working directory.
- Render batching: backlog replay and live events re-render at most once per frame.
- New optional env `CMUX_BIN`.
