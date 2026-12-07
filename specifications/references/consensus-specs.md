# Consensus specifications

[ethereum/consensus-specs](https://github.com/ethereum/consensus-specs) covers beacon state transitions, fork choice and related consensus behavior. Fork deltas inherit earlier rules.

## Start upstream

Use the repository overview and linked developer guidance to discover fork/feature organization, maintained versus generated sources and test workflows. Read applicable local working instructions before preparing changes.

## Investigate

- Which fork/feature and inherited definitions govern the behavior?
- Which preset and network configuration apply?
- Which maintained sources and fork/preset tests need changes?
- Does payload handling depend on EL or Engine rules?

Prepare changes through the current upstream workflow. Distinguish tested configurations from deployed-network behavior and cross-client agreement.
