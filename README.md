# tl-spec

The specification of the **tl (task ledger) formats**: ledger of task in which humans and AI coding agents coordinate work in a Git repository.


## Documents

The specification lives in [`spec/`](spec/). The root holds this README, the changelog and the license.

| Document | Defines |
|---|---|
| [`spec/task.md`](spec/task.md) | The task: the task document (Markdown with a frontmatter block), notes, statuses and allowed changes, claims and leases, dependencies, actors, and what any store of a ledger has to guarantee. Start here. |
| [`spec/terms.md`](spec/terms.md) | Shared vocabulary, including ledger and store, claim and lease, and mutation and event. |
| [`spec/events.md`](spec/events.md) | The event: the record that a change happened. |
| [`spec/project-ledger.md`](spec/project-ledger.md) | The project ledger: a ledger kept as files in a `.tl` directory of a project, with the lock-and-rename protocol for concurrent writers. |

For a worked example, [walk through a complete project ledger](examples/project-ledger/README.md).

The task document is the unit that is stored, sent and edited. A ledger in another kind of store, such as a database or a queue, would get a document of its own and keep the same task documents.

## Versions

One version covers all documents in `spec/`. Versions follow Semantic Versioning and are published as Git tags (`v0.12.0`); changes are listed in [`CHANGELOG.md`](CHANGELOG.md). A ledger carries its own, separate version (`version: 1` in `config.yaml`), which changes only when old programs can no longer read it.

## Planned

- Schemas for the task frontmatter and for an event record.
- Fixture ledgers (valid, invalid, older ones).
- Conformance scenarios that assert on the state of a ledger, so that every implementation can run them.

No implementation code lives here.

## Worked example

See the [complete project ledger](examples/project-ledger/README.md) for two task documents and their shared event history.

## Implementations

- [`tl`](https://github.com/aholbreich/tl), the command-line tool the format grew out of.

## License

[MIT](LICENSE)

## Out of scope and open questions

*Informative.* Subjects that were left out on purpose, so that this version describes existing ledgers without change.

- **Acceptance criteria.** A defined `## Acceptance` section with a checklist, and what a writer does with unchecked items on close.
- **More note kinds,** for example `handoff` and `decision`, and multi-line notes.
- **Events that carry their content.** A `note_added` event does not contain the note, so a ledger cannot be rebuilt from its events or sent as a stream of events. Whether the task document or the event becomes the primary record in a store such as a queue is an open decision.
- **Ledgers in a database or a message queue.** A document for each will be written when an implementation needs it. Until a second kind of store is defined, the line between this document and `project-ledger.md` is untested and rules may move.
- **Ledger identity.** A task identifier is unique only within its ledger. Tasks from several ledgers in one store need an identifier for the ledger.
- **A revision of the task document.** Stores without a lock need a way to say "change this task only if it is still the version I read".
- **A format version inside the task document,** so that a document that travels alone can say which rules it follows.
- **Concurrent changes in separate copies of a ledger,** and how to merge them.
- **Identifier width.** Three characters give 46,656 identifiers per ledger.
- **Notifications, due dates, areas, links to specification files, synchronisation with external trackers.**
- **A conformance kit:** fixture ledgers, schemas for the frontmatter and the event record, and scenarios that assert on the state of a ledger.
