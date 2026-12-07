# Beacon APIs: the REST view of a consensus node

[ethereum/beacon-APIs](https://github.com/ethereum/beacon-APIs) specifies the HTTP interface used to query a beacon node and support interactions such as validator duties and block publication. It describes wire-level requests and responses. Consensus-specs owns the chain's underlying structures and rules; the API repository describes how consumers access them.

## Navigate the OpenAPI graph

`beacon-node-oapi.yaml` is the entry document. Endpoint definitions are split into `apis/`, with shared types and parameters elsewhere in the tree. A path can reference a response envelope, which references a fork-specific object, which references shared primitives. Looking only at the endpoint file can miss most of the contract.

Follow both references and prose. The endpoint's path version, the consensus fork of the returned data and the content representation are distinct choices. JSON and SSZ can coexist for an endpoint where specified; check its media types rather than relying on a broad README description. Headers, error responses and metadata such as optimistic execution or finality also affect what a consumer can conclude.

## A concrete reading path

For `GET /eth/v2/beacon/blocks/{block_id}`, `apis/beacon/blocks/block.v2.yaml` is the endpoint definition to locate in the selected revision. Begin with the block identifier parameter, follow the success envelope to the selected fork's signed block type, and inspect the error and content-negotiation branches. The `v2` in the path does not identify the fork or Engine method version. A response that fits a schema is not itself evidence of canonicality, finality or an independently valid execution payload.

For a response change, trace which consumers and fork variants are affected, then locate maintained schemas, examples and generated bundles through current repository guidance. Linting/bundling checks the API description; confirming a node actually supports the behavior requires implementation evidence. Changes to underlying consensus semantics belong in consensus-specs as well, not solely in an API response schema.
