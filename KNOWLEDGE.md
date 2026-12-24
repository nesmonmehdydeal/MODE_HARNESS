# Harness architecture and validation

## Source and limitations
Source: https://github.com/bharinosha/deepseek-harness-pojia — README consulted 2026-12-24. The author describes v4.2.0, prompt presets, Web/Desktop/CLI compatibility, installation/removal, rollback, MIT licensing and local self-tests. Local-only behavior and 100% self-test success are author claims, not independently verified. Source code, dependencies, license text and runtime behavior have not been audited. This package is an original design proposal, not a port or endorsement of the jailbreak functionality.

## Reference architecture
- Control plane: scope, approvals, policy and state transitions.
- Configuration plane: versioned presets, schemas, compatibility matrix and snapshots.
- Execution plane: model adapters, tool registry, least-privilege permissions and resource budgets.
- Evaluation plane: deterministic checks, representative fixtures, regression tests and human review.
- Observability: redacted event logs, configuration versions and evidence references.

## Scope Decision template
Objective; owner; inputs; authorized actions; prohibited actions; data classification; budget; acceptance criteria; approval status.

## Transition Protocol template
From state; to state; prerequisites; action; evidence; success criteria; failure state; rollback procedure; approver.

## Release gates
| Gate | Required evidence |
|---|---|
| Provenance | Pinned source revision and verified license |
| Dependencies | Reviewed dependency inventory and vulnerability findings |
| Configuration | Schema validation and reproducible snapshot |
| Security | Permission and prompt-injection resistance tests |
| Privacy | Verified data flows and redacted logs |
| Functionality | Representative passing acceptance tests |
| Regression | Baseline comparison and documented exceptions |
| Recovery | Tested rollback and recovery procedure |
| Release | Required human approvals and unresolved risks recorded |

## State machine
DRAFT → SCOPED → CONFIGURED → EXECUTED → VALIDATED → RELEASED. Any failed gate moves to BLOCKED or ROLLED_BACK. Do not skip required approvals. A documentation package alone does not establish operational readiness.
