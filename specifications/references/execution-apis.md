# Execution APIs

[ethereum/execution-apis](https://github.com/ethereum/execution-apis) defines public execution JSON-RPC and the inter-client Engine API. Shared encoding does not imply wallet/provider access to Engine methods.

## Start upstream

Follow the repository overview to contribution, tooling and test guidance. Inspect applicable local working instructions and current workflows for coordination, compatibility and validation requirements.

## Investigate

- Is the change to a public method/schema or a fork-specific Engine contract?
- Which types, prose constraints, errors and independent method versions apply?
- Which callers and EL/CL dependencies are affected?
- Does fixture generation require client implementation support?

Prepare definitions and tests through that workflow. Separate schema/build results from implementation or interoperability evidence.
