# Task Ledger (tl) Format

[![Spec version](https://img.shields.io/github/v/release/aholbreich/tl-spec?label=spec)](https://github.com/aholbreich/tl-spec/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

The specification of the **tl (task ledger) format**: a ledger of tasks, kept as plain files in a Git repository, in which humans and AI coding agents coordinate work.

A task is one Markdown file. Its frontmatter holds the state a program needs (status, claim, dependencies, an open question); its body holds what a person reads (description and notes). This is a task in which an agent has stopped to ask a human a question:

```markdown
---
id: task-x3n
title: Add login validation
status: pending_human
priority: medium
type: task
created_at: 2026-05-17T00:35:00Z
updated_at: 2026-05-17T01:15:22Z
created_by: human
assignee: null
depends_on:
  - task-k5g
claim:
  actor: null
  claimed_at: null
  expires_at: null
  heartbeat_at: null
pending:
  question: |-
    Which message should we show for an invalid email?
    The current draft says “Enter a valid email address.”
  requester: pi
  requested_at: 2026-05-17T01:15:22Z
tags:
  - auth
references:
  - login-rules.md
  - src/auth/login.go
  - tests/auth/login_test.go
  - https://example.org/issues/412
---

## Description

Apply the agreed validation rules to the login form.

## Notes

- 2026-05-17T01:02:11Z [pi] note: Empty passwords and malformed email addresses are rejected in unit tests.
- 2026-05-17T01:03:00Z [pi] blocked: The shared login test service is offline; the form submission check cannot run.
- 2026-05-17T01:07:00Z [human] note: The test service is back online. Retry the submission check.
- 2026-05-17T01:11:00Z [human] resolved: Keep the submit button enabled and show validation errors when the user submits.
- 2026-05-17T01:14:00Z [pi] note: Verified that an invalid address shows an inline error and sends no request. Only the message wording is undecided.
```

The full file, a second task and the event history of both are in the [worked example](examples/project-ledger/README.md).

## Documents

The specification lives in [`spec/`](spec/).

| Document | Defines |
|---|---|
| [`spec/task.md`](spec/task.md) | The task: the task document (Markdown with a frontmatter block), notes, statuses and allowed changes, claims and leases, dependencies, actors, and what any store of a ledger has to guarantee. Start here. |
| [`spec/terms.md`](spec/terms.md) | Shared vocabulary, including ledger and store, claim and lease, and mutation and event. |
| [`spec/events.md`](spec/events.md) | The event: the record that a change happened. |
| [`spec/project-ledger.md`](spec/project-ledger.md) | The project ledger: a ledger kept as files in a `.tl` directory of a project, with the lock-and-rename protocol for concurrent writers. |

The task document is the unit that is stored, sent and edited. A ledger in another kind of store, such as a database or a queue, would get a document of its own and keep the same task documents.

## Implementations

- [`tl`](https://github.com/aholbreich/tl), the command-line tool the format grew out of.

Written a reader or a writer for the format? Open a pull request that adds it to this list.

## Versions

One version covers all documents in `spec/`. Versions follow Semantic Versioning and are published as Git tags and [releases](https://github.com/aholbreich/tl-spec/releases) (`v0.12.0`); changes are listed in [`CHANGELOG.md`](CHANGELOG.md). A ledger carries its own, separate version (`version: 1` in `config.yaml`), which changes only when old programs can no longer read it.

## Feedback and contributing

- **A rule is unclear, or two rules contradict each other:** [open an issue](https://github.com/aholbreich/tl-spec/issues/new/choose).
- **You want to change or extend the format:** read the [open questions](#out-of-scope-and-open-questions) first, then open a proposal issue. [`CONTRIBUTING.md`](CONTRIBUTING.md) says what a proposal needs.
- **General discussion and questions about using a ledger:** [Discussions in the `tl` repository](https://github.com/aholbreich/tl/discussions).
- **A bug in the `tl` command-line tool:** [issues in the `tl` repository](https://github.com/aholbreich/tl/issues).

## Planned

- Schemas for the task frontmatter and for an event record.
- Fixture ledgers (valid, invalid, older ones).
- Conformance scenarios that assert on the state of a ledger, so that every implementation can run them.

No implementation code lives here.

## Out of scope and open questions

*Informative.* Subjects that were left out on purpose, so that this version describes existing ledgers without change. These are the places where input is most useful.

- **Acceptance criteria.** A defined `## Acceptance` section with a checklist, and what a writer does with unchecked items on close.
- **More note kinds,** for example `handoff` and `decision`, and multi-line notes.
- **Events that carry their content.** A `note_added` event does not contain the note, so a ledger cannot be rebuilt from its events or sent as a stream of events. Whether the task document or the event becomes the primary record in a store such as a queue is an open decision.
- **Ledgers in a database or a message queue.** A document for each will be written when an implementation needs it. Until a second kind of store is defined, the line between `task.md` and `project-ledger.md` is untested and rules may move.
- **Ledger identity.** A task identifier is unique only within its ledger. Tasks from several ledgers in one store need an identifier for the ledger.
- **A revision of the task document.** Stores without a lock need a way to say "change this task only if it is still the version I read".
- **A format version inside the task document,** so that a document that travels alone can say which rules it follows.
- **Concurrent changes in separate copies of a ledger,** and how to merge them.
- **Identifier width.** Three characters give 46,656 identifiers per ledger.
- **Notifications, due dates, areas, links to specification files, synchronisation with external trackers.**
- **A conformance kit:** fixture ledgers, schemas for the frontmatter and the event record, and scenarios that assert on the state of a ledger.

## License

[MIT](LICENSE)
