<!-- SPDX-License-Identifier: EUPL-1.2 -->
# Implementation plans

Every numbered plan of the repository lives here. The code and the tests remain the structural sources; a plan
describes a piece of work, not the state of the product.

## Naming

- Mandatory format: `PLAN-NNN-minimal-description.md`.
- `NNN` is dense and follows the order of the registry below.
- `PLAN-001` is reserved for the acceptance file (`PLAN-001-recette.md`): everything requested and not finished yet,
  item by item, with its state. It stays outside the dense numbering.
- A finished plan moves to `archive/`; it keeps its number.
- A numbered plan lives here and nowhere else.

## Active plans

| Plan | Subject |
|---|---|
| [PLAN-001](PLAN-001-recette.md) | Acceptance file: open requests, checks and decisions |
| [PLAN-004](PLAN-004-core-aspnetcore-maui-packages-and-host-operations.md) | Core, ASP.NET Core and MAUI packages, host-recorded operations, embeddable views (1.2.0) |

## Archived plans

| Plan | Outcome | ADR |
|---|---|---|
| [PLAN-002](archive/PLAN-002-file-logging-and-public-log-reader.md) | File writer, public log reader, rule store and change signal implemented on develop (1.0.1) | None |
| [PLAN-003](archive/PLAN-003-log-write-filter-search-exclusions-async-text-files.md) | Write filter, search exclusions, asynchronous reading and plain-text files, published in 1.1.0 | None |
| [PLAN-005](archive/PLAN-005-initial-scope.md) | Initial scope delivered, 0.1.0 published on NuGet (numbered PLAN-001 until 2026-12-03) | None |
