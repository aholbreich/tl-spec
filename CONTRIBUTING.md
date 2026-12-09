# Contributing

This repository holds the text of the Task Ledger Format and its examples. No implementation code lives here; bugs in the `tl` command-line tool belong in [its own repository](https://github.com/aholbreich/tl/issues).

## Which way to go

| You have | Do this |
|---|---|
| A typo, a broken link, or wording that can be clearer without changing a rule | Open a pull request. |
| A rule that is unclear, or two rules that contradict each other | Open an issue with the "Unclear or contradictory rule" template. |
| A change or an addition to the format | Open an issue with the "Proposal" template before writing any text. |
| A general question, or an idea that is not yet a proposal | Use [Discussions in the `tl` repository](https://github.com/aholbreich/tl/discussions). |

## Proposals

The current version describes ledgers as existing tools write them, so the first question for every proposal is what happens to those ledgers. A proposal says:

1. **The situation.** What happens in a real ledger today that the format handles badly or not at all.
2. **The rule.** What a reader or a writer would have to do, in the words the specification would use.
3. **Existing ledgers.** Whether a ledger written today stays valid, and whether a program written for the current version can still read a ledger that uses the change.
4. **Alternatives.** What else was considered, including leaving it to implementations.

Check [Out of scope and open questions](README.md#out-of-scope-and-open-questions) first. Several subjects are listed there as deliberately open, and a proposal for one of them can refer to it.

## Writing specification text

- Use the key words MUST, SHOULD and MAY in capitals only for requirements, as described in section 2 of [`spec/task.md`](spec/task.md). Mark sections without requirements as *informative*.
- Say which role a requirement is for: a reader or a writer.
- Use the terms in [`spec/terms.md`](spec/terms.md). Add a term there before using a new one.
- When a rule changes, change the [example ledger](examples/project-ledger/) so that it stays valid.
- Add an entry under "Unreleased" in [`CHANGELOG.md`](CHANGELOG.md). One version covers all documents in `spec/`; the version number is set at release.

## License

Contributions are accepted under the [MIT license](LICENSE) of this repository.
