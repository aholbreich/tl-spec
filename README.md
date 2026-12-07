# tl-spec

The specification of the **task ledger format**: a directory of plain files in which humans and AI coding agents coordinate work in a Git repository.

**Status: not started.** There is no specification text here yet and nothing in this repository is normative.

## Why a separate repository

The format is the contract. Any program that follows it can read and write a ledger: a command-line tool, an editor or agent extension, a web view. None of them owns the format.

## What will live here

- The specification text: directory layout, task file, status rules, claims and leases, note grammar, event log, and the write protocol for concurrent writers.
- JSON Schemas for the task frontmatter and for an event line.
- Fixture ledgers (valid, invalid, older layouts).
- Conformance scenarios that assert on directory state, so that every implementation can run them.

No implementation code.

## Implementations

- [`tl`](https://github.com/aholbreich/tl), the command-line tool the format grew out of.

## License

To be decided before the first published version.
