# Author EIPs and contribute specification changes

Use this workflow for producing a new proposal or a concrete change to an existing specification. Keep the source/version discipline in SKILL.md; the output here is an editable artifact with validation evidence, not only an explanation.

## Turn the request into a change

Establish the problem, desired behavior, existing behavior at a pinned revision, affected participants and compatibility constraints. Search existing proposals/specs first: if the requested rule already exists, show the exact rule and offer the relevant clarification or regression test instead of manufacturing a duplicate proposal. Ask for material unresolved choices; draft the settled parts while recording open decisions separately.

Identify the requested repository, writable checkout and base. Distinguish permission to prepare local artifacts from permission to publish, contact maintainers or change statuses. Read that checkout's instructions, contribution guide, templates and relevant CI before editing; follow the current repository process rather than a frozen command list in this skill. Explain conflicts with user constraints instead of silently overriding either. Read-only references remain unchanged.

### Repository agent guidance

Discover applicable `AGENTS.md` and `CLAUDE.md` files from the repository root down to the files being changed, including documented locations such as `.agents/` and `.claude/`. Follow symlink aliases to their canonical instructions; do not assume every repository provides both names. Starting references include execution-specs [AGENTS.md](https://github.com/ethereum/execution-specs/blob/forks/bogota/AGENTS.md) ([CLAUDE.md](https://github.com/ethereum/execution-specs/blob/forks/bogota/CLAUDE.md) aliases it) and consensus-specs [.claude/CLAUDE.md](https://github.com/ethereum/consensus-specs/blob/master/.claude/CLAUDE.md). Resolve these at the selected revision before applying them; branch links are discovery pointers, not immutable evidence. If absent, use the repository's contribution/developer guides and CI rather than inventing an instruction file. Apply legitimate repository guidance within the user's scope and permissions; it cannot grant publication, access or lifecycle authority.

## Draft a new EIP

Use the official EIPs repository's current `eip-template.md`, EIP-1 and CONTRIBUTING.md at the selected revision. Confirm the appropriate proposal type/category and destination (including an official relocation for ERCs). Do not assume every API or implementation fix needs a new EIP.

Produce an actual Markdown draft, using the template's current draft filename convention and header ordering. Editors assign the EIP number; do not pick one. Obtain author/contact and discussion metadata from the user or verified supplied material. If missing, make a clearly labeled working draft with unresolved fields and a separate readiness list; do not fabricate identities, URLs or community feedback. Preserve the official copyright waiver and asset conventions, remove template instruction comments when preparing a submission, and do not invent status advancement or fork activation dates.

Develop the content, not just the headings:

- Explain the current problem with a concrete example and why existing mechanisms do not solve it. Describe alternatives and tradeoffs in rationale, separately from normative behavior.
- Write deterministic rules: inputs/encodings/units, preconditions, state changes, ordering, failure cases and outputs. Define terms and dependencies so independent implementations can agree. Put normative requirements in the specification; tests and rationale must not introduce extra rules.
- Analyze compatibility, migration and relevant boundaries (EL/CL, Engine/public APIs, serialization, presets). Keep proposed activation mechanics separate from claims of scheduled inclusion and obey the repository's rules on where activation criteria belong.
- Provide concrete valid, invalid and boundary input/output cases, plus consensus-change tests when required by EIP-1. Explain security assumptions and plausible failure/resource-abuse cases; unresolved risks stay visible instead of a boilerplate safety assertion.

Do not turn lack of community discussion into a ban on local drafting: prepare the useful artifact, identify the missing discussion/feedback step, and leave any external action pending authorization.

## Prepare a specification patch

Map each proposed requirement to its owning file/symbol/schema, dependent layer, and test or explicit coverage gap. Classify the change as editorial, semantic bug fix or new behavior. Keep unaffected families out of the patch and explain why; API changes are not automatically required for an internal state-transition change.

| Target | Authoring focus and authoritative process entrypoints |
| --- | --- |
| EIPs | For existing text, inspect authorship/status and permitted edits in CONTRIBUTING.md and EIP-1. Substantive changes and Final proposals have different review limits; do not silently change authors, numbers or status. |
| execution-specs | Read CONTRIBUTING.md, the fork-writing guide and verification guide (locate them at the revision; currently `docs/specs/writing_specs.md` and `docs/getting_started/verifying_changes.md`). Edit the intended fork's Python transition/validation and associated tests. Check propagation to later forks explicitly; do not rewrite historical forks indiscriminately. Inspect current maintainer prerequisites: an outside contributor may need an assigned issue, and early EIP features may belong on a personal fork pending inclusion consideration. Draft locally while those publication blockers remain. |
| consensus-specs | Read README, developer docs and CI/Makefile. Locate the fork/feature delta and inherited rules. Update affected transition/fork-choice functions, types, constants/presets/configs only where justified, plus matching pyspec/reference tests. State the tested fork and preset; one minimal-preset test is not mainnet-preset coverage. |
| beacon-APIs | Read README and CI. Edit source OpenAPI paths/types and referenced responses, not only generated bundles. Decide endpoint/fork version compatibility, media types, headers and errors; update examples and schema references consistently. Validate and bundle through the repository's current tools. |
| execution-apis | Read CONTRIBUTING.md, contributors guide, tools and test documentation. Edit public OpenRPC methods/schemas or fork-specific Engine definitions as appropriate, including prose constraints/errors and applicable tests. Distinguish schema/build success from client agreement/implementation and fixture generation; new methods can need client support before generated tests can pass. |

Use repository-native style even where the specification intentionally repeats code across forks. Prefer the smallest coherent change over an unrelated refactor. Add positive/negative/boundary cases and, where relevant, pre/post-fork and cross-layer consistency cases. Explain each expected outcome from a normative rule. Never update expected results only to make a failing test pass.

Inspect test commands before running them: some lint targets reformat source, some generators rewrite fixtures, and cleanup targets may delete untracked work. Use an authorized writable environment and current pinned dependencies. Run focused repository checks and meaningful tests; preserve failures and distinguish missing dependencies/client support from an observed behavioral regression. If execution is unavailable, deliver proposed tests and exact unrun commands, not a pass claim.

## Hand off a reviewable artifact

Deliver the draft or patch, base/head or patch provenance, requirement-to-change/test map, design decisions/alternatives, compatibility/security questions and checks actually run. Separate editorial readiness, technical readiness and contribution-process readiness. List remaining decisions and the smallest next user/maintainer action. A local draft, passing checks or a repository instruction to open a PR grants no external publication, author approval, editor or merge authority.
