# Consensus specifications: fork documents that become executable tests

[ethereum/consensus-specs](https://github.com/ethereum/consensus-specs) describes the beacon chain: state transitions, validator operations, fork choice, networking and related structures. Those are different parts of consensus. A state-transition check can pass while a separate fork-choice or networking question remains unanswered.

## Read a fork as a delta

The maintained specifications are Markdown containing prose, types, constants and Python-like functions. Fork documents usually describe what changes from earlier forks; an unchanged function or type may be defined in a predecessor. Feature work can also exist separately before being incorporated into a fork. Reading only one document is therefore not equivalent to reading the complete rules for that fork.

`specs/` is the starting map for fork and feature documents. Follow inherited definitions and the particular domain—beacon-chain processing, fork choice, validator behavior or networking—rather than assuming every consensus change belongs in the main state transition.

Two other parts of the repository answer different questions:

- `presets/` supplies compile-time parameter sets, including small configurations useful for testing.
- `configs/` supplies runtime network configuration, including fork-related settings. A network can share a preset with another network while using different configuration.

Resolve both before interpreting a constant or test. A minimal-preset result is not automatically evidence about mainnet-sized structures.

## How documents become evidence

Build tooling under `pysetup/` extracts and composes specification code into executable Python used by the test harness. Editing generated Python alone loses the maintained source change. The test tree separates cases under `tests/core/`, fixture producers under `tests/generators/`, and consumer-facing formats under `tests/formats/`. For example, operation fixtures describe pre-state, an operation and expected post-state or failure; fork-choice tests exercise another kind of behavior.

For an attestation change, trace the relevant type and processing/validation functions through their inherited definitions, then find matching operation and fork-boundary cases. For execution-payload acceptance, also follow the Engine calls into execution-apis and the EL's validation responsibilities. A CL test with an execution-engine stub does not establish real EL/CL interoperability.

Use current repository documentation and local working guidance to identify maintained sources, generation steps and appropriate test coverage. The overview here explains the moving parts, not a replacement contribution process.
