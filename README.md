# Juniper & Flame — Table Ordering System

A self-contained, browser-based restaurant ordering demo with three connected screens.

## Pages

- `index.html` — customer menu and table ordering. Choose tables 1–6, add dishes, send an order, track its live stage, leave feedback, or report an issue. Use `?table=1` through `?table=6` in the URL to preselect a table.
- `kitchen.html` — live kitchen display. Move orders through **Received → Preparing → Ready → Completed**, flag delays, filter tickets, and enable new-order sounds.
- `reception.html` — front-of-house dashboard. Search/filter orders, inspect itemized details and stage history, complete orders, manage delays, resolve complaints, monitor all six tables, review feedback, and export a CSV report.

## Data and synchronization

Orders, complaints, feedback, settings, and per-table carts persist in `localStorage`. Open pages in multiple tabs or windows: `BroadcastChannel` and storage events synchronize updates automatically. Every order receives a unique table-specific ID such as `JF-T03-1041`.

No installation or build step is required. Open `index.html` in a modern browser, then use the Kitchen and Reception links in the header. The kitchen page includes a **Reset demo data** control.