# Task Ledger Format: Project Ledger

**Version:** 0.12.0 (draft)
**Ledger version:** 1
**Date:** 2026-09-08 (release date of `tl` 0.12.0, the version this document describes)

A project ledger is a task ledger kept as plain files in a `.tl` directory of a project, usually a Git repository. This document defines that directory and how several programs write to it safely. It is part of the [Task Ledger Format](../README.md): the task document and the allowed changes are defined in [`task.md`](task.md), the event record in [`events.md`](events.md).

Section numbers such as "task 6.2" refer to `task.md`.

## 1. Conformance

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in capitals.

The roles **reader** and **writer** are those of task 2. A program that accesses a project ledger MUST satisfy the requirements of `task.md`, of `events.md` and of this document.

## 2. Ledger directory

```
.tl/
  config.yaml      REQUIRED
  tasks/           REQUIRED   one file per task
    task-x3n.md
  events.jsonl     REQUIRED   event log
  .lock            created on demand; lock file for writers
  README.md        OPTIONAL   explains the directory to a human
```

1. The ledger directory MUST be named `.tl`.
2. **Finding the ledger.** A program that is started somewhere inside a directory tree looks for a `.tl` directory in the current directory and then in each parent directory in turn. The nearest one is the ledger.
3. All text files in a ledger directory MUST be encoded in UTF-8 without a byte order mark. Writers MUST use LF line endings.
4. Readers MUST ignore files and directories in `.tl` that this document does not define. Writers MUST NOT delete them.

## 3. config.yaml

A YAML mapping with these keys:

| Key | Type | Requirement | Meaning |
|---|---|---|---|
| `format` | string | REQUIRED for new ledgers | The value `tl`. Identifies the directory as a task ledger. |
| `version` | integer | REQUIRED | The ledger version (task 13). This document defines version `1`. |
| `default_claim_ttl` | duration | OPTIONAL, default `60m` | The ledger's default lease length (task 7.3). |
| `id_prefix` | string | OPTIONAL | Reserved. If present, MUST be `task`. |
| `default_actor` | string | OPTIONAL | Reserved. |
| `actors.require_actor` | boolean | OPTIONAL | Reserved. |

1. A writer that creates a ledger directory MUST write `format: tl` and `version: 1`.
2. A reader that finds no `format` key SHOULD treat the directory as a project ledger of version 1. Ledgers created before the marker existed lack it.
3. A reader that finds a `format` value other than `tl`, or a `version` it does not support, MUST NOT interpret the directory as a ledger of this specification. A writer MUST NOT change such a directory.
4. A duration is one or more groups of a decimal number followed by a unit, without spaces. The units are `h` (hours), `m` (minutes) and `s` (seconds). Examples: `60m`, `2h`, `1h30m`.
5. Readers MUST ignore keys they do not know. Writers that change `config.yaml` MUST keep them.

## 4. Task files

1. The task document (task 4) of the task with identifier *id* is the complete content of the file `tasks/<id>.md`. Nothing else is stored in that file.
2. The `id` field of the document MUST equal the file name without `.md`.
3. A file in `tasks/` whose name ends in `.tmp` is a write in progress or the remains of an interrupted one. Readers MUST ignore such files.
4. Readers MUST ignore files in `tasks/` whose name does not end in `.md`, and MUST ignore subdirectories.
5. **Unique identifiers** (task 11, item 2). A writer that creates a task draws an identifier (task 4.4) while it holds the lock (section 6) and checks that `tasks/<id>.md` does not exist. If it exists, the writer draws again.

## 5. Event log

`events.jsonl` holds the events of the ledger ([`events.md`](events.md)) in the order in which the mutations happened.

1. The file consists of lines. Every line is one event record followed by a line feed.
2. A writer MUST only append. It MUST NOT change, reorder or delete existing lines.
3. Before appending, a writer MUST make sure the file is empty or ends with a line feed, and MUST add one if it does not.
4. A writer MUST append each event with a single write call.

## 6. Write protocol

Every mutation (task 6.2) follows the same steps. A writer MUST perform them in this order.

1. **Lock.** Open `.tl/.lock`, creating it if it does not exist, and take an exclusive advisory lock on it: `flock(2)` with `LOCK_EX` on POSIX systems, `LockFileEx` with `LOCKFILE_EXCLUSIVE_LOCK` on Windows. If the lock is held, wait and retry. A writer SHOULD give up after 5 seconds and report that the ledger is busy, without changing anything.
2. **Read.** Read the task file, and any other task file the decision depends on, after the lock is held. A writer MUST NOT decide on the basis of anything it read before it held the lock.
3. **Check.** Verify that the mutation is allowed (task 6 to 8). If it is not, release the lock and change nothing.
4. **Write the task.** Write the complete new task document to `tasks/<id>.md.tmp`, then rename that file to `tasks/<id>.md`. The rename replaces the old file in one step, so a reader sees either the old or the new document and never a partial one. A removal deletes `tasks/<id>.md` instead.
5. **Append the events.** Append the event or events to `events.jsonl` (section 5).
6. **Unlock.** Release the lock.

Rules:

1. One lock covers one mutation. A writer MUST NOT keep the lock while it waits for a human, a model or the network.
2. Readers take no lock.
3. `.lock` holds no data. A writer MUST NOT write to it.
4. A writer that finds a `.tmp` file while it holds the lock MAY delete it.
5. If a writer fails after step 4 and before step 5, the task file is correct and the log lacks a line. This is permitted; the task document is authoritative (`events.md` 5).

This protocol provides items 3 and 4 of task 11: the lock makes read, check and write one step with respect to other writers, and the rename keeps partial documents from readers.

## 7. Version control

*Informative, except where a key word appears.*

A ledger directory is meant to be committed together with the project it belongs to, so that the tasks and their history can be read at any commit.

1. `.lock` SHOULD NOT be committed. Files ending in `.tmp` SHOULD NOT be committed.
2. The lock coordinates programs that work on the same directory. It does not coordinate separate clones of a repository. Two clones can change the same task or append to the event log, and the changes meet in a merge. This version defines no merge rules; see Appendix C of `task.md`.

## Appendix A. Example

*Informative.*

`.tl/config.yaml` as written by `tl` 0.12:

```yaml
# tl task ledger: https://github.com/aholbreich/tl
format: tl
version: 1
default_claim_ttl: 60m
id_prefix: task
actors:
  require_actor: true
```

A ledger directory with two tasks:

```
.tl/
  config.yaml
  README.md
  events.jsonl
  tasks/
    task-k5g.md
    task-x3n.md
```

The content of `tasks/task-x3n.md` and the matching lines of `events.jsonl` are shown in Appendix A of `task.md`.
