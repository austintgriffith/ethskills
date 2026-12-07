# Beacon APIs

[ethereum/beacon-APIs](https://github.com/ethereum/beacon-APIs) defines Beacon REST contracts. Consult consensus-specs for underlying consensus rules.

## Start upstream

Look for agent files, then inspect README/contribution guidance and CI for maintained sources, generated bundles and validation tools.

## Investigate

- Which endpoint/fork variant and referenced types apply?
- What do parameters, media types, headers, errors and prose require?
- What consumer-visible change and compatibility expectations justify a patch?

Prepare affected schemas, examples and tests through upstream guidance. Endpoint versions are distinct from consensus forks and Engine versions. Schema validity does not establish canonicality, finality or node support.
