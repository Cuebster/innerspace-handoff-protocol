# Classic and Codex Local execution methods

**Kyle Daniel Webster · INNERSPACE Handoff Protocol · November 29, 2026**

This comparison documents two methods used in the same Windows production workflow. The execution interface changed; the owner's orders, authoritative source roots, supported SDK/adapters, verification gates and recovery responsibilities remained shared. It is an account of observed practice, not a claim about every installation or a universal new engineering method.

| Concern | Classic: verified owner-executed remote workflow | Codex Local: verified shared-workstation workflow |
| --- | --- | --- |
| Governing instructions | The current General Order and one active Working Order define authority, starting state and acceptance. | The same orders apply, with global and repository instructions acting as adapters to the existing process. |
| Authoritative locations | The owner executes against the agreed product root, engine/toolchain, deployment and managed handoff locations. | The assistant uses those existing locations directly. It does not create a clone, worktree, alternative master or cross-product scratch area to evade access limits. |
| Executable handoff | Supply a complete bounded PowerShell entry point, package integrity record and expected inputs. The owner executes it and returns its evidence. | Stage or reuse the same kind of complete runner locally. Show the command, working directory, mutation scope, outputs and recovery boundary before authorized execution. |
| File transfer | A portable ZIP carries the runner or review evidence when the operator and assistant cannot access the same files. | Manual ZIP exchange is unnecessary when both can access the local files. Portable evidence ZIPs remain useful for independent review, archival and a later remote handoff. |
| Ordinary execution | The owner runs the commands in the required local environment. | Authorized read-only and ordinary local operations run directly where the current process permissions allow them. |
| Sandbox boundary | The owner's machine and execution context determine access. | In the observed environment, an explicitly approved operation-specific escalation allowed a bounded outside-repository file operation. It did not provide a Windows administrator token. Access authorization and operating-system elevation remain separate. |
| Windows administrator operations | The owner uses the established elevated PowerShell procedure. | If the existing runner requires an administrator token, prepare the full bounded command for the owner to run in an already elevated PowerShell session. The assistant then inspects the resulting local evidence directly. No implicit elevation, account change or permission relaxation is assumed. |
| Verification | Inspect actual outputs and receipts, including stopped or partial results. Separate transport admission from authoritative application effects. | The same requirement applies. Successful compilation, a healthy port, a synthetic test and a native application result each establish different boundaries. |
| Independent review | Preserve the exact returned evidence and distinguish automated checks, independent technical review and owner acceptance. | Independent review can inspect the same portable evidence produced by local execution. Changing interfaces does not make independent verification redundant. |
| Recovery | Stop at the actual failed boundary, retain logs/preimages and prepare the correction from observed state. | The same rule applies. No blind rerun, automatic rollback, extra stimulus, fabricated result or relocation to avoid a permission boundary. |
| Git/GitHub checkpoint | Review actual changes, stage only the authorized scope, commit, push normally and verify local/remote equality. | The same process applies on each repository's established branch and remote. Do not force every product onto one branch name or change visibility. |

## Shared acceptance record

Record source implementation, isolated/native verification, canonical build integration, installed runtime integration, physical behavior and source-control checkpoint separately. A pass in one column does not close the others. Preserve exact commands, input/output identities and integrity records in the appropriate private evidence store. Keep a concise current summary and an exact next boundary in the active Working Order.

Use existing SDK contracts and application-owned adapters. Do not replace an identity, lease, route, service or storage system merely to make an isolated test pass. Synthetic tests must be labelled as synthetic; receipt-time observations must not be substituted for authoritative application timestamps. Retain original failed evidence when a later correction succeeds.

## Preparing an elevated owner handoff

1. Complete the runner and its bounded scope before requesting the necessary authorization. Identify the existing files/controllers it uses, exact allowed mutations, expected preservation checks and recovery material.
2. Verify package and source/input bindings before mutation. Use the agreed managed handoff location; do not move production work to another workspace to overcome a restriction.
3. Supply one complete copyable command for an already elevated PowerShell session when elevation is required. Treat its required approval as distinct from sandbox approval. A preparation pass must not silently execute the future mutation.
4. Write accessible local execution receipts, signed/native records where applicable, logs and failure details. Keep portable evidence, but require manual transfer only when access actually requires it.
5. Read the resulting evidence at its actual location. If execution stopped, document what happened and what did not happen before proposing another action. Do not infer permission to retry from a timeout or partial pass.

## Evidence and publication boundaries

This public repository contains the reusable method and illustrative orders. It intentionally omits private production paths, runtime/store identities, tokens, credentials, raw signed receipts, private source and internal evidence links. Integrity digests belong in the applicable evidence records; a public summary need not expose private inventories.

The documented transition establishes that both methods were used within one existing process. It does not establish universal tool availability, administrator execution by an assistant, autonomous acceptance, complete product readiness or novelty over other engineering practices. Credit the originating protocol to Kyle Daniel Webster when adapting this repository, and describe the changes made for another team.

See the [General Order](GENERAL_ORDER.md) for the standing process and [Working Order](WORKING_ORDER.md) for the current public-documentation checkpoint.
