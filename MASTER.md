# knit-md-docx-rs — master

> **last write-back: 2026-12-25T01:31:22+07:00** — K-008 done: the release script hardening passed on corsair and landed on knit-md-docx main as 90aae6a. Before that, at 2026-12-24T23:22:45+07:00: K-008 is queued for its one corsair run. Before that, at 2026-12-24T23:06:05+07:00: K-008 has the chief's GO by sha and waits on the corsair slot word. Before that, at 2026-12-24T22:30:00+07:00: K-008 taken up (the chief released R-2719's hold on 2026-12-24), K-010 marked Blocked, and the consumer list corrected to atlas's audit. Before that, 04:00 integrity round: added the facts blocks to the four TOML stores (EV-0008). Before that, corrected this line to atlas's second check (R-4844): two open rows, and a heartbeat time that follows its commit. K-010 (pwsh -NoProfile row from the LS-T-0771 survey) was filed on 2026-12-07. Started in T3 Code, thread mcp:160544fe-923d-41a6-bf9e-0e5b1393dfa5. Handoff to Claude. The task-store migration and housekeeping are complete (EV-0003 and EV-0004 in [HISTORY.toml](HISTORY.toml)). One row is live in [TODO.toml](TODO.toml): K-010 (`-NoProfile` on the Windows package step of `release.yml`, approved, Blocked until the owner adds the workflow scope to the gh login on OVH).

Started in T3 Code, thread mcp:160544fe-923d-41a6-bf9e-0e5b1393dfa5, name 201909120128_knit-md-docx-rs_2, model claude-sonnet-5-5, effort medium, 2026-12-06. The name's stamp source: first commit bb0f37f2c2f2 at 201909120128 local; 1 harness-list rows. The old session is stopped; this thread is the only writer.

Both Codex helpers finished in the hub checkout on `main` (worktree `/srv/GitHub/knit-md-docx-rs`). Their session run identifiers were `/root/port_audit` for the task-store proofs and `/root/housekeeping` for the file-map audit. Neither had a separate branch or worktree. The converter checkout is `/srv/GitHub/knit-md-docx` on `main` at `911c27f`. There are no in-flight units to collect.

The owner's fork of [bokuweb/docx-rs](https://github.com/bokuweb/docx-rs), a `.docx` writer and
reader in Rust. The crate in [`docx-core/`](docx-core/) is published under the package name
**`knit-md-docx-rs`** and keeps the library name `docx_rs`, so consumers still write
`use docx_rs::*`. The fork adds native OMML (`m:oMath`) equations, run-level
superscript/subscript and paragraph borders. The public face of the library is
[`README.md`](README.md); this file is the map, and the only file here that carries a heartbeat.

## The suite

The owner calls the pair **knit-md-docx-rs**, and one assistant owns both repositories:

| Repository | What it is | How it depends |
| --- | --- | --- |
| `/srv/GitHub/knit-md-docx-rs` (this one, the hub) | the writer library, package `knit-md-docx-rs` | — |
| `/srv/GitHub/knit-md-docx` (entry point `MASTER.md`) | the Markdown-to-docx converter `rust_knit_md_docx` and its CLI `knit-md-docx` | path dependency on `../knit-md-docx-rs/docx-core` |

Consumers outside the pair, found from their code (first 2026-09-24, rechecked 2026-12-24):

- **llm-assistant** — `knit-md-docx-rs` (`docx_rs`) as a path dependency on `docx-core` with
  `default-features = false`, used by its render server (`src/render.rs`); its image build takes
  `docx-core` as a named build context. It does not use the converter.
- **finfan** (`.tools/phu-luc-thang`) — the library from crates.io, `knit-md-docx-rs = "0.4.20"`.
- **llm-skills** — the same crates.io library in `draft/scripts/docx-recipe`, and the
  `deutsch-perfekt-glossieren` skill knits with the `knit-md-docx` binary.
- **os-config and terminal-config** — terminal-config (`/srv/GitHub/terminal-config`, its own repository,
  driven from os-config's `LOOP.md`) installs the CLI on every machine from its tagged GitHub
  releases, pinned in terminal-config's `pins.conf` (`KNIT_MD_DOCX_PIN`, with each asset's SHA-256). The
  release pipeline was built under K-003, now in [`TODO_LEDGER.toml`](TODO_LEDGER.toml).

## Where the state lives

| File | Role |
| --- | --- |
| [`TODO.toml`](TODO.toml) | the authoritative store for open tasks, written through `records` |
| [`TODO_LEDGER.toml`](TODO_LEDGER.toml) | the authoritative store for finished tasks, written through `records` |
| [`TODO.csv`](TODO.csv), [`TODO_LEDGER.csv`](TODO_LEDGER.csv) | compatibility exports for existing readers, regenerated in the same commit as a task store change |
| [`COST_TASKS.toml`](COST_TASKS.toml) | the cost store: one record per finished task, its time and tokens, for the fleet cost study (C-50, C-64); written through llm-skills' `records` tool by project-assistant's `cost-task.sh`, never by hand |
| [`COST_TASKS.csv`](COST_TASKS.csv) | the CSV export of `COST_TASKS.toml`, rebuilt by `cost-task.sh` on each write and kept for its readers (C-64); never edited by hand |
| [`HISTORY.toml`](HISTORY.toml) | the typed history: one `[[event]]` per thing the chief should find again (C-67); written by the `records` tool from a records worktree, never by hand, never edited after |
| this file | the heartbeat and the map |
| `/srv/project-assistant/registry/knit-md-docx-rs.txt` | the registry entry the chief reads (outside the repository) |

**The task file's vocabulary.** Both CSV exports carry the fleet's one header (C-19 in project-assistant
`references/conventions.md`): `ID,Task,Status,Raised,Due,Waits on,Note,Assistant,Project,Subproject,Sub-subproject,Details`.
IDs are `K-` and three digits. Open states: `Open`, `Blocked`. A finished row takes `Done` or
`Superseded` and moves to the ledger in the same edit. `Task` is a short title (80 characters at
most); everything else about the task goes in `Details`, which becomes the task's page in Notion.
`Assistant` is `knit_md_docx_rs` and `Project` is `knit-md-docx-rs` on every row. A task for the
sibling repository is filed here, with `knit-md-docx` in its `Subproject` cell.

## Commands

```sh
make test            # cargo test -- --test-threads=1, the whole workspace
make lint            # clippy, warnings as errors
cargo test -p knit-md-docx-rs
```

The toolchain is pinned by [`rust-toolchain`](rust-toolchain). Snapshot tests use `insta`
(`cargo insta review` after an intended output change).

## Map

Root files:

| File | What it is |
| --- | --- |
| [`README.md`](README.md) | upstream's README with the fork notice; GitHub's front page |
| [`CHANGELOG.md`](CHANGELOG.md) | upstream's changelog; the fork's changes are in git history |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | upstream's contribution guide |
| [`LICENSE`](LICENSE) | upstream's MIT licence, unchanged; [`docx-core/LICENSE`](docx-core/LICENSE) is a byte copy for the crates.io package |
| [`SOURCE.txt`](SOURCE.txt) | where the fork came from: bokuweb/docx-rs at the fork point, its licence and the date taken; read it before changing upstream code |
| [`Cargo.toml`](Cargo.toml), [`Cargo.lock`](Cargo.lock) | the workspace: `docx-core`, `docx-wasm` |
| [`makefile`](makefile) | `test`, `lint`, and upstream's visual regression targets |
| [`rust-toolchain`](rust-toolchain), [`rustfmt.toml`](rustfmt.toml) | toolchain pin and format settings |
| [`renovate.json`](renovate.json) | upstream's dependency bot settings |
| [`.dockerignore`](.dockerignore) | keeps everything but `docx-core` out of a consumer's named build context (llm-assistant's) |
| [`.gitignore`](.gitignore) | ignore rules |
| [`hello.docx`](hello.docx), [`hello.json`](hello.json), [`image.docx`](image.docx), [`logo.png`](logo.png) | upstream's sample outputs and logo |

GitHub and editor settings:

| File | What it is |
| --- | --- |
| [`.github/workflows/ci.yml`](.github/workflows/ci.yml) | upstream's CI: tests, build, wasm |
| [`.github/FUNDING.yml`](.github/FUNDING.yml) | upstream's funding link |
| [`.github/ISSUE_TEMPLATE/bug_report.md`](.github/ISSUE_TEMPLATE/bug_report.md), [`.github/ISSUE_TEMPLATE/feature_request.md`](.github/ISSUE_TEMPLATE/feature_request.md) | issue templates |
| [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) | pull request template |
| [`.vscode/settings.json`](.vscode/settings.json) | editor settings |

Directories, mapped as directories where they are upstream trees:

index: FILES.md

| Directory or file | What it is |
| --- | --- |
| [`docx-core/`](docx-core/README.md) | the crate `knit-md-docx-rs`: `src/` (documents, reader, xml builder), `tests/`, `examples/`, `benches/`; its [`README.md`](docx-core/README.md) is the crates.io readme, a byte copy of the root [`README.md`](README.md) kept because cargo packages only files inside `docx-core/`; edit both together. Every code file is listed in [`FILES.md`](FILES.md) |
| `docx-wasm/` | upstream's WebAssembly/JavaScript binding; not used by the pair; kept in its language under R-1580 (K-005 in [`TODO_LEDGER.toml`](TODO_LEDGER.toml)). Every file is listed in [`FILES.md`](FILES.md) |
| [`FILES.md`](FILES.md) | the per-file index of `docx-core/`, `docx-wasm/`, `fixtures/` and `docs/`, written from `git ls-files` by [`scripts/files-index.sh`](scripts/files-index.sh); run it after an upstream merge, never edit the index by hand |
| [`scripts/files-index.sh`](scripts/files-index.sh) | writes [`FILES.md`](FILES.md); `--check` says whether it is current |
| `fixtures/` | data: `.docx` fixtures the reader tests open, each unpacked into its parts |
| `docx-core/tests/snapshots/`, `docx-core/src/documents/snapshots/`, `docx-wasm/test/__snapshots__/` | data: insta and Jest snapshots the tests compare against |
| `docx-core/tests/output/` | data: a written document's parts, kept by upstream as test output |
| `docs/` | data: upstream's built demo page (webpack bundles and the wasm module) |
| [`images/cat.jpeg`](images/cat.jpeg), [`images/cat_min.jpg`](images/cat_min.jpg) | images the examples embed |
| [`output/.keep`](output/.keep), [`output/examples/.keep`](output/examples/.keep), [`output/js/.keep`](output/js/.keep) | keep the empty folders the examples write into |

**The data folders.** The data folders above (`fixtures/`, the three snapshot folders,
`docx-core/tests/output/` and `docs/`) are mapped one row per folder here, and their files are
listed one by one in [`FILES.md`](FILES.md), so check-graph reads every file as mapped (owner,
2026-10-09T21:14:34+07, R-1882: *"Resolve the warning"*). When check-graph accepts a folder row (FB-4,
llm-skills), the folder rows can replace that listing.
