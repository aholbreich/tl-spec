# Task

**Version:** 0.12.0
**Date:** 2026-09-08 (release date of `tl` 0.12.0, the version this document describes)

This document defines the task and the rules for changing it. It does not say where a ledger is kept.
The taks is Markdown file in which humans and AI agents record requiremnts, claim work, hand over and acomplishing it.

Version 0.12.0 is the first version. Its number matches [`tl`](https://github.com/aholbreich/tl) 0.12.0, because it describes the format as it exists in ledgers written by that version. It adds no features.

## 1. Structure of the specification

The specification consists of four documents.

| Document | Defines |
|---|---|
| `task.md` (this document) | The task: the task document, notes, statuses and the allowed changes, claims, dependencies, references and actors. Also what any store of a ledger has to guarantee. |
| [`events.md`](events.md) | The event: the record that a change happened. |
| [`project-ledger.md`](project-ledger.md) | The project ledger: a ledger kept as files in a `.tl` directory of a project, usually a Git repository. |
| [`terms.md`](terms.md) | Vocabulary shared by the task, event and project ledger rules. |

The task and event rules hold wherever a ledger is kept. The project ledger is the only kind of store defined so far.

The unit that is stored, sent and edited is the **task document**: a text in Markdown with a YAML frontmatter block (section 4). Wherever a ledger is kept, it keeps task documents; no other form of a task is defined.

## 2. Conformance

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in capitals.

Two roles are defined:

- A **reader** is a program that reads a ledger and never changes it.
- A **writer** is a program that changes a ledger. A writer is also a reader.

A program conforms as a reader or as a writer if it satisfies every requirement that this document and [`events.md`](events.md) state for that role, and every requirement of the document that defines the kind of ledger it accesses, such as [`project-ledger.md`](project-ledger.md). Sections marked *informative* contain no requirements.

## 3. Terms

Shared terms are defined in [Terms](terms.md).

## 4. Task document

### 4.1 Structure

A task document is UTF-8 text without a byte order mark. It consists of a frontmatter block followed by a Markdown body:

```
---
<frontmatter>
---

<Markdown body>
```

1. The first line MUST be exactly `---`. The frontmatter ends at the next line that is exactly `---`.
2. The body is everything after that line. It MAY be empty.
3. Writers MUST use LF line endings and MUST end a non-empty document with a line feed.

### 4.2 Frontmatter syntax

The frontmatter is a YAML mapping, restricted to the constructs below. The restriction exists because YAML parsers differ in how they type unquoted values; a document written with these constructs reads the same everywhere.

Writers MUST write only these constructs:

| Construct | Form | Example |
|---|---|---|
| Key | Plain, at the start of the line, followed by `:` | `status: open` |
| Null | The word `null` | `assignee: null` |
| String, plain | Unquoted, on one line | `title: Add login validation` |
| String, single-quoted | `'...'`, a quote inside is doubled | `title: 'Fix: it''s broken'` |
| String, double-quoted | `"..."` with backslash escapes | `title: "123"` |
| String with line breaks | Literal block scalar `\|-`, content indented two spaces deeper | see `pending.question` in the [example task](../examples/project-ledger/.tl/tasks/task-x3n.md) |
| Empty list | `[]` | `tags: []` |
| List | One item per line, `- ` indented two spaces | `  - auth` |
| Nested mapping | Keys indented two spaces | `claim:` followed by `  actor: null` |

Rules:

1. A writer MUST quote a string that an unquoted YAML value could be read as something else: a string that looks like a number, a boolean, null or a date, that is empty, or that contains `: `, ` #`, or leading or trailing white space, or that starts with a character YAML gives a meaning to.
2. Writers MUST NOT write comments, anchors, aliases, tags, flow mappings, non-empty flow lists, folded scalars or more than one YAML document.
3. Writers MUST NOT wrap a long value over several lines.
4. **Typing by field.** A reader MUST give every value the type that section 4.5 states for its field, whatever type a YAML parser would guess. In particular a timestamp is read as the string that is written, and a `title` of `yes` or `123` is a string.
5. Readers MUST accept every construct in the table. Readers MAY accept other YAML.

### 4.3 Timestamps

Every timestamp is an RFC 3339 date-time in UTC with the `Z` suffix and a precision of whole seconds, for example `2026-05-17T00:45:40Z`. Writers MUST write this form, unquoted. Readers SHOULD accept any RFC 3339 date-time.

### 4.4 Identifier

1. A task identifier consists of the prefix `task-` followed by one or more characters from `a` to `z` and `0` to `9`.
2. An identifier is unique within its ledger. A writer that creates a task MUST generate three such characters at random and MUST make sure, in the way defined for the store, that no task in the ledger has that identifier.
3. An identifier, once assigned, MUST NOT change. It SHOULD NOT be reused in the same ledger after its task was removed; removed identifiers appear in the events.

### 4.5 Frontmatter fields

| Field | Type | Requirement | Meaning |
|---|---|---|---|
| `id` | string | **REQUIRED** | The task identifier (4.4). |
| `title` | string | **REQUIRED**, not blank, one line | Summary of the work. |
| `status` | string | **REQUIRED** | One of the six statuses in section 6. |
| `priority` | string | **REQUIRED** | `low`, `medium` or `high`. |
| `type` | string | RECOMMENDED | Free-form kind of work, for example `task`, `bug`, `chore`. |
| `created_at` | timestamp | **REQUIRED** | When the task was created. Never changes. |
| `updated_at` | timestamp | OPTIONAL | When the task document was last changed. |
| `created_by` | string | OPTIONAL | The actor that created the task. Never changes. |
| `assignee` | null | OPTIONAL | Reserved. Writers MUST write `null`. |
| `depends_on` | list of strings | OPTIONAL, may be empty | Identifiers of tasks that must be `done` first (section 8). |
| `claim` | mapping | OPTIONAL | The current claim (section 7). |
| `pending` | mapping | Conditional | Present if and only if `status` is `pending_human` (6.3). |
| `tags` | list of strings | OPTIONAL, may be empty | Free-form labels. |
| `references` | list of strings | OPTIONAL | Context for the task, such as relevant file paths or URLs (section 9). Omitted when empty. |

The `claim` mapping:

| Field | Type | Meaning |
|---|---|---|
| `actor` | string or null | The claiming actor. |
| `claimed_at` | timestamp or null | When this actor first claimed the task. |
| `expires_at` | timestamp or null | End of the lease. |
| `heartbeat_at` | timestamp or null | When the claim was made or last renewed. |

All four are null when the task is not claimed. All four are set when it is.

The `pending` mapping:

| Field | Type | Meaning |
|---|---|---|
| `question` | string, may contain line breaks | What the human is asked to decide or provide. |
| `requester` | string | The actor that asked. |
| `requested_at` | timestamp | When it asked. |

Rules:

1. Writers MUST write the fields in the order of the tables above, so that two writers produce the same text for the same task and changes produce small diffs.
2. **Preservation.** A writer MUST keep every frontmatter key it does not know, with its value unchanged, when it rewrites a task document. Readers MUST ignore keys they do not know.
3. A writer MUST set `updated_at` to the current time whenever it changes a task document.
4. `created_at` MUST NOT be later than `updated_at`.

### 4.6 Body

The body is Markdown. Level-2 headings (`## `) divide it into sections.

1. Two section names are defined: `Description` and `Notes`. A task has at most one of each.
2. `## Description` holds the statement of the work. A writer that creates a task with a description MUST put it there.
3. `## Notes` holds the note trail defined in section 5.
4. **Preservation.** Any other section, and any text before the first heading, belongs to whoever wrote it. A writer MUST keep it byte for byte, in its place, when it rewrites a task document.
5. A writer that adds `## Notes` to a body without one MUST add it after all existing content.

## 5. Notes

The note trail is the shared record of what was done, decided and found on a task. It is what lets one actor continue where another stopped, and it stays with the task when the session that wrote it is gone.

### 5.1 Grammar

A note is one line in the `## Notes` section:

```
- <timestamp> [<actor>] <kind>: <message>
```

```abnf
note    = "- " timestamp " [" actor "] " kind ": " message
kind    = (ALPHA / "_") *(ALPHA / DIGIT / "_" / "-")
message = *(%x20-10FFFF)      ; any characters except line breaks
```

1. `timestamp` follows 4.3. `actor` follows section 10.
2. A message MUST be a single line. A writer MUST replace every run of white space in the message, including line breaks, with one space, and MUST remove leading and trailing white space.
3. A writer MUST append a new note after the last line of the `## Notes` section. It MUST NOT insert a note anywhere else.
4. Writers MUST NOT change or delete an existing note line.
5. Readers MUST tolerate lines in `## Notes` that do not match the grammar and SHOULD show them as they are.

### 5.2 Kinds

| Kind | Written when |
|---|---|
| `note` | An actor records progress, a finding, a result or a handover. |
| `blocked` | A task is blocked; the message is the reason (6.2). |
| `resolved` | A pending question is answered; the message is the answer (6.3). |
| `cancelled` | A task is cancelled; the message is the reason (6.2). |

Readers MUST accept any kind that matches the grammar. Further kinds may be defined by later versions.

## 6. Status

### 6.1 The six statuses

| Status | Meaning | Claim | `pending` |
|---|---|---|---|
| `open` | Work exists and nobody holds it. | none | absent |
| `in_progress` | An actor holds the task. | set | absent |
| `blocked` | Work cannot continue for a stated reason. | none | absent |
| `pending_human` | Work waits for a human answer. | none | present |
| `done` | Work is finished. | none | absent |
| `cancelled` | Work was given up on purpose. | none | absent |

The columns "Claim" and "`pending`" are invariants. A writer MUST leave every task it changes in a state that satisfies them. A reader that finds a `pending` mapping on a task whose status is not `pending_human` MUST ignore the mapping; existing ledgers contain such tasks.

`done` and `cancelled` are final. A task in a final status MUST NOT change status again.

### 6.2 Mutations

Each row is one mutation. A writer MUST perform it only from the listed statuses, MUST make all listed changes together in one new version of the task document, and MUST record the listed event ([`events.md`](events.md)).

| Mutation | From | To | Other changes | Event |
|---|---|---|---|---|
| create | (none) | `open` | New task document; empty claim | `created`, then one `reference_added` per reference |
| claim | ready task (7.2) | `in_progress` | Set claim | `claimed` |
| renew | `in_progress`, own active claim | `in_progress` | New `expires_at` and `heartbeat_at` | `claim_renewed` |
| release | `in_progress` | `open` | Clear claim | `released` |
| close | `open`, `in_progress` | `done` | Clear claim | `closed` |
| cancel | `open`, `in_progress`, `pending_human` | `cancelled` | Clear claim; remove `pending`; append `cancelled` note | `cancelled` |
| block | `open`, `in_progress` | `blocked` | Clear claim; append `blocked` note | `blocked` |
| unblock | `blocked` | `open` | | `unblocked` |
| ask | `open`, `in_progress` | `pending_human` | Clear claim; set `pending` | `pending_requested` |
| resolve | `pending_human` | `open` | Remove `pending`; append `resolved` note | `pending_resolved` |
| add note | any | unchanged | Append `note` note | `note_added` |
| refine | any non-final | unchanged | Change `title`, `priority`, `type`, `tags` or the description | `refined` |
| add reference | any | unchanged | Add to `references` | `reference_added` |
| remove reference | any | unchanged | Remove from `references` | `reference_removed` |
| add dependency | any non-final | unchanged | Add to `depends_on` (section 8) | `dependency_added` |
| remove dependency | any non-final | unchanged | Remove from `depends_on` | `dependency_removed` |
| remove task | `cancelled` | (none) | The task document leaves the ledger | `removed` |

Rules:

1. A writer MUST NOT close, cancel, release or remove a task on which a different actor holds an active claim (7.1), unless the person or program directing the writer has explicitly asked to override that claim.
2. A task MUST NOT be removed while another task lists it in `depends_on`.
3. Adding a reference that is already present, or a dependency that is already present, is not a mutation: the writer MUST NOT change the document and MUST NOT record an event. The same holds for removing one that is absent.

### 6.3 Asking a human

`pending_human` records a question in a structured field so that a program can find open questions and a human can answer them. The claim is released while the task waits, because nobody is working on it. After the answer the task is `open`; whoever continues claims it again.

## 7. Claims and leases

### 7.1 Active and expired claims

A claim is **active** at a point in time if `claim.actor` is not null and `claim.expires_at` is later than that time. A claim whose `expires_at` has passed is **expired**. An expired claim gives its actor no rights.

### 7.2 Readiness

A task is **ready** if all of the following hold:

1. its status is `open`, or its status is `in_progress` and its claim is expired;
2. every task in `depends_on` exists and has status `done`.

Only a ready task can be claimed.

### 7.3 Claiming

1. A writer MUST NOT claim a task that is not ready, unless the person or program directing it has explicitly asked to override an active claim.
2. To claim, the writer sets `status` to `in_progress`, `claim.actor` to its actor, `claim.claimed_at` and `claim.heartbeat_at` to the current time, and `claim.expires_at` to the current time plus the lease length.
3. The lease length is the one the actor asked for, otherwise the ledger's default lease length (section 11), otherwise 60 minutes.
4. A claim on a task whose previous claim is expired replaces that claim. The event is `claimed`.

### 7.4 Renewing

An actor that holds an active claim and claims the same task again renews its lease: the writer sets `expires_at` to the current time plus the lease length and `heartbeat_at` to the current time. `claimed_at` does not change. There is no separate heartbeat operation.

### 7.5 Clocks

Leases are compared against the wall clock of the machine that evaluates them. Machines that share a ledger may disagree by seconds or minutes. Lease lengths SHOULD therefore be long compared with expected clock differences.

## 8. Dependencies

1. Every entry in `depends_on` MUST be the identifier of a task in the same ledger.
2. A task MUST NOT depend on itself. The dependency graph MUST NOT contain a cycle. A writer MUST check both before it adds a dependency.
3. Readers MUST treat a dependency on a task that does not exist as not satisfied.

## 9. References

Use `references` to give a human or agent context for the work: for example, the path to the code to change, the tests that describe expected behavior, or the URL of an issue that explains a decision. Unlike `depends_on`, references do not affect whether a task is ready. Each reference is an opaque string; external identifiers and free text are also valid.

1. Writers MUST store a reference exactly as given.
2. `references` MUST NOT contain the same string twice.
3. Readers MUST NOT fail on a reference they cannot interpret.

## 10. Actors

An actor is a non-empty string that names who acted. It appears in `created_by`, `claim.actor`, `pending.requester`, in notes and in events.

1. An actor MUST NOT contain white space, `[`, `]` or control characters.
2. A human acting directly SHOULD use the actor `human`, or a name that identifies the person.
3. A program SHOULD use a name of the form `<program>` or `<program>:<detail>`, where `<detail>` tells apart several instances or roles of the same program, for example `claude-code`, `pi:review`.
4. One program in one working session SHOULD use the same actor for every mutation. Claims are compared by exact string equality, so an actor that changes its name loses its claim.
5. The value `unknown` is reserved for a writer that could not determine an actor. A writer MUST NOT claim, release, close, cancel, ask or remove under the actor `unknown`.

## 11. What a store must guarantee

A ledger can be kept in different kinds of store. A document that defines one of them, such as [`project-ledger.md`](project-ledger.md), MUST state how each of the following is provided, and a writer MUST do it that way.

1. **Documents as they are.** The store keeps each task document and returns it without any change. Derived data MAY be kept next to it, for example an index by status, but the task document is the state.
2. **Unique identifiers.** No two tasks in a ledger have the same identifier, also when two writers create tasks at the same moment.
3. **One mutation at a time.** For each mutation, reading the task documents the decision depends on, checking that the mutation is allowed, and storing the new document happen as one step with respect to every other writer. No other writer can change those tasks in between.
4. **Whole documents only.** A reader never sees a task document that is partly written.
5. **Ordered events.** The events of a ledger are kept in the order in which the mutations happened. An event, once recorded, is never changed or removed.
6. **Default lease length.** The ledger has a setting for the lease length used when a claim states none.
7. **Identity and version.** It is defined how a ledger is found and how a program recognises which version of the storage rules a ledger follows.

If a writer stores a new task document and then fails before the event is recorded, the document is correct and an event is missing. This MAY be permitted; the task document is authoritative.

## 12. JSON view

*This section is provisional and may change in the next version.*

Programs often exchange a task as JSON, for example in the output of a command or in an API. The JSON view is derived from the task document and never replaces it.

A task is represented as an object with the frontmatter fields under the same names and with the same types, timestamps as strings, plus:

| Member | Type | Meaning |
|---|---|---|
| `body` | string | The complete Markdown body. |
| `description` | string | The content of `## Description`, without the heading. |
| `notes` | array | The parsed notes, each with `time`, `actor`, `kind` and `message`. |
| `sections` | object | Every other section, keyed by its heading text. |

`references` is always present as an array, also when empty. A program that receives a JSON view and needs to change the task MUST change the task document, not rebuild a document from the view.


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
