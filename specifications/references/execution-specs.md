# Execution specifications: a runnable model of the EL

[ethereum/execution-specs](https://github.com/ethereum/execution-specs), often called EELS, expresses execution-layer rules as executable Python: how a transaction changes state, how the EVM runs, and what makes a block valid. Production clients implement these rules in their own codebases. EELS is a reference model and a source of test fixtures, not the node software an application connects to.

## Where the behavior lives

These are navigation landmarks to verify in the selected checkout:

| Area | What it helps you understand |
| --- | --- |
| `src/ethereum/forks/` | Fork-specific block/transaction validation, state transitions and EVM behavior. A fork includes a complete implementation, so repeated code across forks is deliberate. |
| `tests/` | Python test cases describing initial state, transactions/blocks and expected outcomes, often grouped by fork and proposal. |
| `packages/testing/` | The infrastructure that builds cases, runs transition tools and produces or executes fixtures. A test-framework change is different from a protocol-rule change. |

Start with the fork's transition/validation code for transaction or block questions; descend into the VM for instruction, gas or stack behavior. Compare the predecessor when asking what a fork introduced. A search hit in another fork can describe different semantics even when the function name matches.

## From a proposed rule to client evidence

Python cases can be **filled** through a transition tool to produce JSON fixtures. Clients then consume those fixtures to compare behavior. Successful filling establishes that fixtures were generated; it does not establish that another client passed them. The framework also offers direct RPC-based execution without fixture generation. Read the repository's testing documentation to choose the relevant path and interpret its results.

For an opcode change, a useful starting map is instruction implementation → dispatch/gas helpers → tests for result, state, gas and exceptional execution. For transaction validity, distinguish rejection before execution from a transaction that executes and fails. Keep the EIP's proposed rule, the reference implementation and client test results separate in the explanation.

The repository's own writing, testing and contribution guidance determines how to introduce a fork, propagate changes and validate the patch. Discover that guidance from the overview and local working instructions; this map does not prescribe commands or contribution eligibility.
