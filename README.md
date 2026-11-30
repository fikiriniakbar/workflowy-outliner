<div align="center">

# Workflowy Outliner: Nested Lists, Zoom & Board Views for Windows

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://fikiriniakbar.github.io/workflowy-outliner/)

[![channel](https://img.shields.io/badge/CHANNEL-STABLE-2ea44f?style=plastic&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_10%2F11-84cc16?style=plastic&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/LIC-POSTGRESQL-a3e635?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-7%2B-65a30d?style=plastic&labelColor=0d1117)]() [![score](https://img.shields.io/badge/SCORE-4.9%2F5-f59e0b?style=plastic&labelColor=0d1117)]()

</div>

---

Workflowy Outliner is a hierarchical note-taking and list outliner for Windows / that organizes notes, tasks, and ideas as infinitely nestable bullet lists. Built for large outlines, the desktop app provides content zooming, drag-and-drop subtree reordering, tag filtering, and board views so personal task and project organization stays structured at scale. An offline cache and built-in sync keep edits available across sessions, while a global capture hotkey and deep-link handling support fast entry from anywhere in the system. This README documents the desktop build for administrators and power users maintaining extensive outlines.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Infinite Nesting** — add child bullets beneath any node without a depth limit, and zoom into a node to make it the temporary root of the current view.
- **Drag and Drop Reordering** — drag a bullet and its entire subtree in one gesture; drop indicators show before, after or inside targets.
- **Completion and Hiding** — toggle completion with a checkbox, then hide completed items per node or across the whole outline.
- **Mirrors** — embed a live reference to an existing bullet elsewhere in the tree so the same item appears in multiple contexts.
- **Tags and Search** — annotate bullets with `#tag`, filter the active view by tag, and run search across all nodes.
- **Offline Cache** — read and edit the outline without a connection; queued changes merge automatically on reconnect.
- **Global Capture Hotkey** — open a quick-entry box from any application and append a bullet to a preselected target node.
- **Deep Links** — open internal links that jump directly to a specific node by its identifier.
- **Board Views** — switch the current subtree into a column layout grouped by tag to track tasks and project status alongside the outline.

## How It Works

The application is built around a single hierarchical data model. Every note, task, and idea is stored as a node in one continuous outline tree, and each node can hold child nodes, a completion state, an attached note body, and inline tags. Rendering is virtualized, so only the visible slice of the tree is drawn at any moment; this keeps scrolling and typing responsive even when the outline contains tens of thousands of nodes.

**Outline engine.** Nodes are persisted in a local store and addressed by a stable internal identifier. Because the identifier is independent of position, moving a bullet and its entire subtree is a constant-time operation on the parent reference rather than a rewrite of surrounding content. Edits are journaled before they reach the display layer, which is what allows the app to reopen with an intact outline after an unexpected shutdown.

**Content zooming.** Zooming promotes any node to the temporary root of the current view. The renderer does not copy or filter the tree; it simply changes the traversal entry point and hides ancestors from the breadcrumb, so a zoomed view and the full outline always reflect the same underlying data. Zoom depth is preserved per window, and the breadcrumb restores the previous view in a single step.

**Tag filtering and search.** Inline `#tags` are parsed at write time and recorded in a secondary index alongside node text. Filtering the current view consults that index and narrows the rendered set without altering the tree, so clearing a filter returns the outline exactly as it was. Global search runs against the same index and jumps directly to a matching node by identifier.

**Board views.** Any subtree can be displayed as a board, where each top-level child becomes a column and its descendants become cards. The board is a presentation layer over the same nodes, so dragging a card between columns reassigns its parent in the outline and is reflected immediately in the list view.

**Drag and drop and keyboard moves.** Reordering writes a new parent or sibling position and drops indicators show whether a bullet will land before, after, or inside a target. Equivalent keyboard moves are available for precision work and for environments where pointer input is unreliable.

**Local persistence and capture.** The desktop build maintains an on-disk cache of the outline and a search index that rebuilds incrementally in the background. A system-wide capture shortcut opens a lightweight entry field from any application and appends a bullet to a preconfigured target node, so capture does not interrupt the current task.

**Single-instance behavior.** Launching the executable while it is already running routes the request to the existing window rather than starting a second copy, ensuring one process owns the store and the capture hook.

## Compatibility

Workflowy Outliner targets the Windows desktop directly and is validated against the following baseline. Configurations outside these bounds may still run, but only the ranges below are exercised during release testing.

| Component | Minimum | Recommended |
|-|-|-|
| Operating system | Windows version 1809 (build 17763) | Windows 22H2 or later |
| Architecture | x64 | x64 |
| Processor | Dual-core 1.6 GHz | Quad-core 2.4 GHz |
| Memory | 4 GB | 8 GB or more |
| Display | 1280 x 720 at 100% scaling | x 1080 at 125% scaling |
| Storage | 400 MB available | 2 GB available for outline cache and search index |
| Outline scale | 5,000 nodes | 100,000+ nodes with the search index enabled |
| Runtime | Bundled with the application | Bundled with the application |

Per-feature compatibility notes:

- **Nested bullet lists and content zooming** operate entirely on the local outline model and are available in every supported build, with no dependency on external services.
- **Tag filtering** requires the local search index; indexing runs in the background and remains compatible with outlines that exceed 100,000 nodes when sufficient storage is provisioned.
- **Board views** render within the same windowing model as the outline; multiple displays with mixed scaling factors are supported, and drop indicators align correctly when per-monitor DPI awareness is active.
- **Offline editing** is supported through the local cache. Changes queue locally and reconcile when a connection becomes available; the cache directory should be excluded from aggressive cleanup policies to preserve queued edits.
- **Global quick-capture hotkey** registers at the session level and coexists with the standard tray lifecycle; when another application claims the same combination, an alternate binding can be assigned through configuration.
- **Deep links** are handled through the registered protocol handler, so links open in the installed build even when the application is not already running.
- **Managed environments** are supported through machine-wide policy overrides, allowing administrators to pin update channels, disable telemetry, and enforce cache and logging limits across a fleet.
- **Accessibility** features follow the platform's UI automation model; screen readers and keyboard-only navigation are supported across the outline, filtering, and board surfaces.

The application does not require a separate database engine, background service, or external runtime installation. A single signed installer provisions the desktop application, the protocol handler, the optional startup entry, and the tray integration as one unit.

## FAQ

### How does content zooming affect editing scope?

Zooming into a node makes that node the temporary root of the current view. All edits, filters and board view columns then apply only within that subtree; zooming back out restores the full outline without altering the underlying hierarchy or any node IDs.

### How are tags resolved when filtering a zoomed view?

Tag filters evaluate against the visible subtree first, then optionally against the whole outline. Tags follow a normalized format, so `#Project` and `#project` resolve to the same filter target. Filter state persists per view until reset, and board views can apply the same tag query to group nodes into columns.

### What happens to a subtree when its parent is moved or reorganized?

Moving a bullet relocates the node and all descendants as a single unit, preserving order, completion state and tag assignments. Mirrors pointing at any node inside the moved subtree continue to resolve correctly, since references track the source node rather than its position in the tree.

### Can board views and nested lists share the same data?

Yes. Board views are an alternate projection of the same node tree, not a separate store. Changing a node's completion state or tags from a board column updates the corresponding bullet in list view immediately, and drag-and-drop between columns rewrites the node's attributes rather than duplicating it.

### How does the global capture hotkey target a destination node?

Quick capture appends to the node saved as the default target. Any node can be set as the capture destination from its context menu, and the command-line interface accepts an explicit node ID to override the saved default for a single invocation. Captured bullets inherit the target's current depth.

### What distinguishes the stable and beta update channels?

The beta channel receives builds earlier and may include refinements to board view rendering and search indexing ahead of general availability. Both channels share the same configuration and cache paths, so switching channels does not migrate or discard local outline data.

### Is offline editing reconciled deterministically after reconnecting?

Queued edits apply in the order they were recorded, then merge against the server state with last-write resolution per node. Conflicts on the same node surface in the sync log, and a local snapshot is written before each merge so any reconciliation step can be reviewed or reverted.

## Disclaimer

Workflowy Outliner is provided as a reference implementation for personal task and project organization. The software is distributed under the terms stated in the License section, and this document describes the behavior of the current Windows desktop build only; file paths, configuration keys and sync semantics may change between releases.

The application stores outline data, cached search index shards and log files in the locations listed under Configuration. Operators deploying the build across managed fleets should review `%PROGRAMDATA%\Workflowy\policy.json` before rollout and confirm that machine-wide overrides match local retention requirements.

Sync is designed for merge-on-reconnect: edits made while the sync channel is unavailable remain queued locally and are reconciled when connectivity returns. This model assumes a single active session per account per device. Running the same profile directory against multiple concurrent instances is unsupported and may produce conflicting node states that require manual reconciliation from a backup snapshot in `%APPDATA%\Workflowy\Backups\`.

The global capture hotkey and deep-link handler register system-wide. Administrators who restrict shell integration should verify that the `workflowy://` handler is permitted by endpoint policy, or disable the hotkey via the `globalHotkey` setting before distribution.

No warranty is expressed or implied regarding fitness for a particular purpose, data durability or interoperability with future releases. Validate exports regularly using the `-export` flag, and retain local snapshots before each sync merge when the outline is business-critical.

Telemetry defaults to `basic`; set `telemetry` to `off` in `config.json` to suppress crash and usage reporting entirely. Log verbosity at `debug` increases disk consumption and should be treated as a temporary diagnostic setting rather than a persistent configuration.

Workflowy Outliner is an independent desktop client. This document does not describe the behavior of any other distribution channel, and features present in this build should not be assumed to exist on other platforms.

## License

Workflowy Outliner is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software in both source and binary forms, subject to the conditions below. The license is designed to keep the codebase accessible for individual users, internal teams, and integrators while preserving attribution and limiting liability for the maintainers.

**Grant of rights.** The license grants a worldwide, royalty-exempt, non-exclusive permission to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, provided that the copyright notice and this permission notice are included in all copies or substantial portions of the software. This permits commercial deployment, embedding within larger desktop toolchains, and derivative builds tailored to specific outliner workflows.

**Conditions.** Redistributions of source code must retain the full copyright and permission notice. Redistributions in binary form must reproduce the same notice in the documentation or other materials shipped with the distribution. Modified versions must be clearly marked as such, and any downstream distribution must carry the same license terms so that recipients inherit identical rights.

**Attribution.** The copyright holder and project name must remain visible in the About panel, the bundled license file, and any published derivative. Attribution may not imply endorsement of modified builds by the original maintainers.

**Warranty and liability.** The software is provided "as is," without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use of the software or its derivatives, whether in contract, tort, or otherwise.

**Scope.** This license applies to the Workflowy Outliner desktop build for Windows, including its source files, configuration schemas, and bundled assets authored by the project. Third-party dependencies remain under their respective licenses and are enumerated in the bundled notices file. Users integrating the outliner into commercial products should review those notices independently.

**Compatibility.** The MIT terms are compatible with most permissive and copyleft licenses encountered in desktop software, enabling downstream relicensing only where the combined work explicitly permits it. Maintainers accept contributions under the same license to preserve this compatibility across the project lifecycle.

For the authoritative legal text, refer to the LICENSE file distributed with the Workflowy Outliner build; that document governs in the event of any discrepancy with this summary.