# Beacon APIs: consensus node REST interfaces

[ethereum/beacon-APIs](https://github.com/ethereum/beacon-APIs) describes Beacon REST endpoints and their schemas. Use it for request/response contracts; consult consensus-specs for the underlying consensus rules.

Discover agent files where present, then inspect README/contribution guidance and current CI. They determine source versus generated files, validation/bundling tools and contribution process. If no agent files exist, continue with those upstream guides rather than inventing instructions.

Start at the endpoint definition and follow referenced parameters, types and responses. Check the selected endpoint/fork version, media types, headers, errors and accompanying prose. An endpoint version is not a consensus fork or Engine API version, and schema validity does not establish canonicality or finality.

For a contribution, clarify the consumer-visible change and compatibility expectations before drafting schemas/examples and focused tests. Identify any missing semantics or implementation evidence; a documented endpoint does not prove a node supports or exposes it.
