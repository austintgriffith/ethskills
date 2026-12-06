# Execution specifications: EL behavior

[ethereum/execution-specs](https://github.com/ethereum/execution-specs) describes execution-layer state transitions in Python. It is useful for tracing transaction, block and VM behavior and preparing changes with corresponding tests.

Discover current `AGENTS.md`/`CLAUDE.md` guidance; root `AGENTS.md` and its `CLAUDE.md` alias are starting locations to check, not assumed permanent structure. Read the contribution, spec-writing and verification guides linked by the repository. Use them to select the fork, source layout, test framework, commands and contribution prerequisites.

EL forks have been organized as complete copies. Inspect the selected revision's inheritance/propagation conventions before changing shared definitions or later forks; avoid abstractions that contradict repository style. Trace the intended validation or transition and its test coverage, then identify whether CL/Engine interaction changes too.

Prepare the focused patch and rule-derived tests in an authorized writable target. Report unresolved fork integration, test execution or maintainer-process questions rather than treating a local patch as submission-ready.
