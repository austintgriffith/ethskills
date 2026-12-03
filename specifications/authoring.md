# Author EIPs and specification changes

Use the source/version discipline and evidence format in SKILL.md. Check existing proposals and behavior first: if the rule exists, offer a clarification or regression test instead of a duplicate proposal. Resolve the intended change, writable target/base and material design choices; draft settled parts while recording open decisions.

## Follow repository guidance

Read applicable instructions, contribution guides, templates and CI at the selected revision. Discover `AGENTS.md`/`CLAUDE.md` from root to target files, including documented `.agents/` or `.claude/` locations, and follow symlink aliases. Starting pointers: execution-specs [AGENTS.md](https://github.com/ethereum/execution-specs/blob/forks/bogota/AGENTS.md) ([CLAUDE.md](https://github.com/ethereum/execution-specs/blob/forks/bogota/CLAUDE.md) aliases it); consensus-specs [.claude/CLAUDE.md](https://github.com/ethereum/consensus-specs/blob/master/.claude/CLAUDE.md). These branch links aid discovery, not pinned evidence. Do not invent missing instruction files; use contribution/developer guides and CI where absent.

## Draft a new EIP

Use current EIP-1, CONTRIBUTING.md and `eip-template.md`; confirm type/category and destination, including official ERC relocations. Follow template filename/header, asset and copyright-waiver conventions rather than maintaining a second template here. Editors assign numbers. Obtain author/contact/discussion metadata from verified inputs; missing fields remain explicit working-draft blockers, not fabricated values. Do not invent status advancement or activation dates.

Develop the proposal beyond headings:

- Establish the gap in existing behavior; distinguish normative rules from rationale, alternatives and unproven benefits.
- Define inputs/encoding/units, preconditions, ordering, state changes, failures and outputs precisely enough for interoperable implementations. Tests must not introduce requirements absent from the specification.
- Analyze compatibility, affected layers/interfaces and security/resource-abuse risks. Follow repository rules on where activation criteria belong.
- Supply valid, invalid and boundary input/output cases and consensus-change tests required by EIP-1.

Lack of community discussion does not prevent local drafting; identify that contribution-readiness step without posting externally.

## Prepare a specification patch

Map requirements to owning files/symbols/schemas and tests or coverage gaps. Classify editorial corrections, semantic fixes and new behavior; preserve unaffected families and historical forks.

| Target | Contribution entrypoints and specific concerns |
| --- | --- |
| EIPs | CONTRIBUTING.md and EIP-1 govern authorship/status and substantive versus Final-text edits. |
| execution-specs | CONTRIBUTING.md; locate the writing and verification guides (currently `docs/specs/writing_specs.md`, `docs/getting_started/verifying_changes.md`). Follow fork-copy style and later-fork propagation. Check assigned-issue and early-EIP prerequisites; a local branch can remain useful before upstream submission is eligible. |
| consensus-specs | README, developer docs and CI/Makefile; edit fork/feature deltas and relevant inherited rules, presets/configs and pyspec/reference tests. Do not edit generated Python. Record fork/preset coverage. |
| beacon-APIs | README and CI; edit source OpenAPI paths/types/responses, update examples/references and check version/media/header/error compatibility. Use native lint/bundle tools. |
| execution-apis | CONTRIBUTING.md, contributor/test/tool guides; edit public OpenRPC or fork-specific Engine contracts. Separate schema/build checks, client consensus/implementation and fixture generation; new methods may lack client-backed test support. |

Derive positive, negative, boundary and applicable pre/post-fork/cross-layer tests from the rule. Inspect commands before running: formatters/generators may rewrite source and cleanup targets may delete work. Use an authorized writable environment; report missing dependencies, failures and unrun checks honestly.

Deliver the draft/patch, provenance, requirement-to-change/test map and unresolved design/security questions. Separate editorial, technical and contribution-process readiness, naming the next user/maintainer decision. Local preparation and repository instructions do not authorize external publication or status changes.
