# Consensus specifications

[ethereum/consensus-specs](https://github.com/ethereum/consensus-specs) covers beacon state transitions, fork choice and related consensus behavior. Fork deltas inherit earlier rules.

## Start upstream

Inspect agent guidance, including `.claude/CLAUDE.md` where present, plus README/developer guides and CI. Check their instructions for fork/feature work, generated artifacts and tests.

## Investigate

- Which fork/feature and inherited definitions govern the behavior?
- Which preset and network configuration apply?
- Which maintained sources and fork/preset tests need changes?
- Does payload handling depend on EL or Engine rules?

Prepare changes through the current upstream workflow. Distinguish tested configurations from deployed-network behavior and cross-client agreement.
