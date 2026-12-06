# Execution APIs: public JSON-RPC and Engine

[ethereum/execution-apis](https://github.com/ethereum/execution-apis) defines both public execution JSON-RPC and the Engine interface used between execution and consensus clients. Shared JSON-RPC encoding does not imply a wallet/provider exposes Engine methods.

Inspect applicable agent files, contribution guidance and the repository's contributor, tool and test documentation. Let those sources determine standardization, compatibility, client coordination, validation and fixture-generation requirements.

Choose the public-method/schema definitions or fork-specific Engine specification relevant to the request. Follow referenced types and prose constraints, including errors and fork gates. Resolve method versions independently of public REST paths and specification release names.

For a proposed change, identify affected callers and EL/CL dependencies, then prepare definitions and tests through the upstream workflow. Separate a schema/build result from client implementation or interoperability evidence. Discover any client-backed fixture prerequisites before interpreting missing or failing tests, and report remaining contribution-readiness questions.
