# Changelog

All versions of the Task Ledger Format. One version covers every document in `spec/`.

## Unreleased

Editorial changes only; no rule changes.

- `spec/task.md`: corrected the opening sentence.
- All documents in `spec/`: the header is a list that gives the date of this specification version and names the `tl` release it describes.
- The list "Out of scope and open questions" now lives only in `README.md`; `spec/task.md` no longer repeats it, and the other documents link to the README.
- `README.md`: shows a task document, links the worked example once, and points to where feedback goes.
- Added `CONTRIBUTING.md`, issue templates and a pull request template.

## 0.12.0 — 2026-12-08

First version. The number matches `tl` 0.12.0, because this version describes the format as it exists in ledgers written by that tool version and adds no features.

- `spec/task.md`: the task document (Markdown with a restricted YAML frontmatter), notes, the six statuses and the allowed changes, claims and leases, dependencies, references, actors, and what any store of a ledger has to guarantee.
- `spec/terms.md`: shared terminology for tasks, events and stores.
- `spec/events.md`: the event record and the event names.
- `spec/project-ledger.md`: the `.tl` directory, `config.yaml`, task files, the event log file and the write protocol. Ledger version 1.
- `examples/project-ledger/`: a complete two-task ledger with a walkthrough and event log.
