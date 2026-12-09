# Task Ledger Format: Terms

- **Version:** 0.12.0
- **Date:** 2026-12-08
- **Describes:** the format as written by `tl` 0.12.0 (released 2026-09-08)

These terms are shared across the specification. The linked sections define the rules.

### Ledger

A set of tasks together with the record of the changes made to them, kept in one store.

### Store

Where a ledger is kept, for example a directory, a database or a message queue. See [what a store must guarantee](task.md#11-what-a-store-must-guarantee).

### Project ledger

A ledger kept in a `.tl` directory of a project. See [Project Ledger](project-ledger.md).

### Task

One unit of work.

### Task document

The text that represents a task. See the [task document format](task.md#4-task-document).

### Actor

The name under which a human or a program acts on the ledger. See [Actors](task.md#10-actors).

### Claim

An actor's statement that it is working on a task. See [Claims and leases](task.md#7-claims-and-leases).

### Lease

The period for which a claim is valid. See [Active and expired claims](task.md#71-active-and-expired-claims).

### Mutation

One logical change to a ledger, such as creating a task. See the [mutation table](task.md#62-mutations).

### Event

An audit record produced by a mutation. One mutation can produce several events: creating a task with references produces `created` followed by one `reference_added` per reference. See [Events](events.md).
