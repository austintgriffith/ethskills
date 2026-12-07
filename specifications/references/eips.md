# EIPs: the change proposal, not the complete fork

[ethereum/EIPs](https://github.com/ethereum/EIPs) records individual proposed changes and their rationale. An EIP explains what is being proposed, why, and how it relates to existing behavior. The execution and consensus specifications describe the composed behavior of a fork, which can incorporate many proposals. An EIP's editorial maturity alone does not establish inclusion, deployment or client support.

## Find the right document

Proposal documents live under `EIPS/`; supporting material is associated with them under `assets/`. The published EIP links to its discussion and may name dependencies in its preamble. Follow those links to understand the problem, prior decisions and unresolved objections, rather than treating the specification section as the entire design history.

The repository covers protocol, networking, interface and process proposals. Application-level ERC standards have a separate [ERC repository](https://github.com/ethereum/ercs); follow current upstream routing before creating a new document. Not every implementation bug or clarification needs a new EIP.

## Turn an idea into a useful draft

First locate the behavior the idea would change. Is the request proposing a new rule, clarifying an existing one, choosing an implementation technique, or merely changing deployment/configuration? That distinction determines whether a new proposal is useful and which other repositories might need work.

EIP-1 and the repository's current template provide the authoring process and document structure. Use them directly for metadata, numbering, sections, assets and review requirements. The substantive work is to connect the problem to a precise proposed rule, explain alternatives, and identify compatibility/security implications and testable outcomes. Missing author information, discussion or design decisions should remain visible in a working draft.

For example, an opcode proposal needs a description of its execution semantics and effects, an EL implementation/test plan, and an explanation of its cost and failure behavior. It does not automatically require a new Beacon REST endpoint or a consensus-state field. A proposal that changes the execution payload can have a different, cross-layer footprint.

For an existing EIP, consult its status, authorship, discussion and contribution guidance before choosing the scope of a revision. Editorial acceptance and technical agreement are separate outcomes.
