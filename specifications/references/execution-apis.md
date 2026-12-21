# Execution APIs: two interfaces with different consumers

[ethereum/execution-apis](https://github.com/ethereum/execution-apis) contains public execution JSON-RPC and the Engine API used between consensus and execution clients. They share JSON-RPC encoding but have different consumers and exposure. A wallet provider supporting `eth_*` methods does not thereby expose Engine control of an execution client.

## Public JSON-RPC: methods, schemas and fixtures

Public methods are described in OpenRPC source, with method definitions under `src/eth/` and reusable types under `src/schemas/`. The build composes the split YAML into an OpenRPC document. A method's parameters and result often depend on referenced types and prose, so its short summary is not a complete contract.

The test area contains request/response fixtures, commonly `.io` exchanges. Cases can compare literal responses or mark results `speconly` for schema checks; an optional validation script can assert additional properties. Tooling can validate fixtures against the specification and generate fixtures using a client. Hive's RPC compatibility testing consumes these cases against implementations. These are separate kinds of evidence: a schema build, a schema-valid fixture and a successful exchange with a client answer different questions. Consult current test documentation for the coverage and comparison mode of a case.

For `eth_getBalance`, the useful path is method definition → address/block-selector/result types → examples and error behavior → client fixtures. An interface change may need new tests and client coordination even when no EL state-transition rule changes.

## Engine: fork-scoped coordination between EL and CL

Engine specifications are organized under `src/engine/`, with common concepts and fork-scoped definitions for payload structures and methods. The CL asks the EL to build or validate execution payloads and communicates fork-choice updates. Method versions, payload versions and fork applicability must be read together; they are not derived from Beacon REST endpoint numbers.

For a payload extension, trace the CL's request, the Engine method/structure and the EL's validation or construction of that payload. A public block response may also need representation changes, but that is a separate consumer contract. Read the current compatibility, contributor and tooling guidance before deciding which definitions, fixtures and implementations need coordinated work.
