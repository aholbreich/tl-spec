# tl-spec

The specification of the **task ledger format**: a directory of plain files in which humans and AI coding agents coordinate work in a Git repository.

**Status: draft of version 0.12.0, not released.** The first version takes its number from `tl` 0.12.0, because it describes the format as it exists in ledgers written by that version and adds no features. Any rule may still change before 1.0.

## Why a separate repository

The format is the contract. Any program that follows it can read and write a ledger: a command-line tool, an editor or agent extension, a web view. None of them owns the format.

## Documents

The specification lives in [`spec/`](spec/). The root holds this README, the changelog and the license.

| Document | Defines |
|---|---|
| [`spec/task.md`](spec/task.md) | The task: the task document (Markdown with a frontmatter block), notes, statuses and allowed changes, claims and leases, dependencies, actors, and what any store of a ledger has to guarantee. Start here. |
| [`spec/events.md`](spec/events.md) | The event: the record that a change happened. |
| [`spec/project-ledger.md`](spec/project-ledger.md) | The project ledger: a ledger kept as files in a `.tl` directory of a project, with the lock-and-rename protocol for concurrent writers. |

The task document is the unit that is stored, sent and edited. A ledger in another kind of store, such as a database or a queue, would get a document of its own and keep the same task documents.

## Versions

One version covers all documents in `spec/`. Versions follow Semantic Versioning and are published as Git tags (`v0.12.0`); changes are listed in [`CHANGELOG.md`](CHANGELOG.md). A ledger carries its own, separate version (`version: 1` in `config.yaml`), which changes only when old programs can no longer read it.

## Planned

- Schemas for the task frontmatter and for an event record.
- Fixture ledgers (valid, invalid, older ones).
- Conformance scenarios that assert on the state of a ledger, so that every implementation can run them.

No implementation code lives here.

## Implementations

- [`tl`](https://github.com/aholbreich/tl), the command-line tool the format grew out of.

## License

[MIT](LICENSE)
