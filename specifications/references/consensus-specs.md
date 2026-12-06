# Consensus specifications: CL behavior

[ethereum/consensus-specs](https://github.com/ethereum/consensus-specs) covers beacon state transitions, fork choice and related consensus behavior. Fork specifications describe changes while inheriting earlier rules; an isolated section may therefore be incomplete.

Inspect current agent guidance, including the documented `.claude/CLAUDE.md` location where present, plus README/developer guides and CI. Follow their instructions on fork/feature work, generated artifacts and test execution rather than treating this orientation as an editing policy.

Locate the fork or feature and inherited definitions relevant to the question. Resolve preset and network configuration separately. For changes, ask which transition, fork-choice rule, type or parameter is affected, which source is maintained versus generated, and which fork/preset combinations need tests.

Trace execution-payload dependencies through the Engine API and EL rules when relevant. Prepare changes and tests using the repository's current workflow; distinguish local test coverage from deployed-network behavior or cross-client agreement.
