# Execution specifications

[ethereum/execution-specs](https://github.com/ethereum/execution-specs) describes execution-layer state transitions in Python.

## Start upstream

Look for `AGENTS.md` and `CLAUDE.md`; the root files have served as canonical guidance and an alias. Read the repository's contribution, spec-writing and verification guides for current layout, workflow and prerequisites.

## Investigate

- Which fork's transaction, block or VM rule is affected?
- How are fork copies, shared definitions and later-fork propagation handled at this revision?
- Which tests exercise the rule, and do CL/Engine interactions change?

Use upstream guidance to prepare the focused patch and tests. Identify remaining fork-integration, validation or contribution-readiness questions.
