# Task Ledger Format: Events

- **Version:** 0.12.0
- **Date:** 2026-12-08
- **Describes:** the format as written by `tl` 0.12.0 (released 2026-09-08)

This document defines the record for an [event](terms.md#event). It is part of the [Task Ledger Format](../README.md). The changes themselves, and which event each one produces, are defined in section 6.2 of [`task.md`](task.md). Where events are kept is defined for each kind of store, for a project ledger in [`project-ledger.md`](project-ledger.md).

## 1. Conformance

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in capitals. See [Terms](terms.md) for [mutation](terms.md#mutation) and [actor](terms.md#actor). The [reader and writer roles](task.md#2-conformance) and [timestamp format](task.md#43-timestamps) are defined in `task.md`.

## 2. Event record

An event is a JSON object with these members:

| Member | Type | Requirement | Meaning |
|---|---|---|---|
| `time` | timestamp | REQUIRED | When the mutation happened. |
| `event` | string | REQUIRED | The event name (section 3). |
| `task_id` | string | REQUIRED | The task that was changed. |
| `actor` | string | REQUIRED | The actor that made the change. |
| `value` | string | Per event | Extra data, see section 3. Omitted when not defined for the event. |

1. Writers MUST write an event as one JSON object without line breaks.
2. Readers MUST ignore members they do not know and MUST skip events whose name they do not know.
3. Readers MUST tolerate an event without `actor` and a `value` on any event; existing ledgers contain such events.

## 3. Event names

| Event | Recorded for the mutation | `value` |
|---|---|---|
| `created` | create | |
| `claimed` | claim | |
| `claim_renewed` | renew | |
| `released` | release | |
| `closed` | close | |
| `cancelled` | cancel | |
| `blocked` | block | |
| `unblocked` | unblock | |
| `pending_requested` | ask | |
| `pending_resolved` | resolve | |
| `note_added` | add note | |
| `refined` | refine | |
| `reference_added` | add reference; create, once per reference | The reference that was added. |
| `reference_removed` | remove reference | The reference that was removed. |
| `dependency_added` | add dependency | |
| `dependency_removed` | remove dependency | |
| `removed` | remove task | The reason for the removal. |

## 4. Order

1. A writer MUST record the events of a mutation after it has stored the new task document, and in the order given in section 6.2 of [`task.md`](task.md).
2. The events of a ledger are kept in the order in which the mutations happened. An event, once recorded, MUST NOT be changed or removed.

## 5. Authority

The task documents are the state of the ledger. Events are an audit trail: they say that something happened, when, and by whom. They do not contain enough to rebuild the task documents, and a reader MUST NOT derive a task's current state from them.

Whether events should carry their content, so that a ledger could be rebuilt from them or sent as a stream, is left open; see [Out of scope and open questions](../README.md#out-of-scope-and-open-questions).

## Worked example

See the [walkthrough](../examples/project-ledger/README.md) and its [event log](../examples/project-ledger/.tl/events.jsonl).
