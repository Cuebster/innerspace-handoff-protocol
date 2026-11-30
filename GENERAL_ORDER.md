# Example General Order

**Kyle Daniel Webster · InUtero / INNERSPACE Handoff Protocol**

The General Order defines how work moves through the stack. Read the active [Working Order](WORKING_ORDER.md) for the assignment and acceptance gate. Start from the current repository, verified build, and test receipts. Present measured state outranks remembered state.

## Stack and rung cadence

- Work from the stack’s A–Z plan. Give each major component its own A–Z plan and put routine fixes on its current rung.
- Complete one bounded rung at a time. Read the relevant source and evidence before changing it. Preserve accepted behavior outside the assignment and reuse the existing SDK and adapter routes.
- At module acceptance, record its SDK contract and adapter endpoint. Confirm the host can call that endpoint and verify the owning component’s result. Track module acceptance and host integration acceptance separately.
- Close a rung when the evidence satisfies its gate. Record failures and partial results with their exact scope.

## Directory and delivery practice

- Give source, SDK installations, build candidates, incoming handoff ZIPs, and evidence distinct, agreed locations. Keep one active copy of each. Reuse existing directories and record where older copies were archived. Protect working roots and verified artifacts during cleanup.
- For a remote Windows handoff without shared file access, supply a portable ZIP, integrity record and one complete PowerShell block. For shared local execution, use the existing managed runner and evidence directly; manual ZIP exchange is not mandatory. In both cases the runner verifies expected inputs before mutation, preserves portable evidence and uses only the agreed source/handoff locations.
- Use a complete PowerShell entry point where that is the established execution procedure. Record actual commands, working directory, affected files, outputs and authorization scope. Approved sandbox escalation and a Windows administrator token are separate. If elevation is required, the owner executes the complete bounded command in an already elevated session and the assistant inspects local results. Preserve failed evidence before preparing a correction.
- A reading handoff is documentation. An executable handoff identifies the files it changes, the checks it runs, and the evidence it returns.

## Git, GitHub, and handoff

1. Before work, check the local branch and commit, the working-tree state, and the GitHub target. Inspect differences and preserve unrelated changes.
2. After verification, update affected project records with the result and evidence. Stage only the reviewed scope. Commit locally, push through the agreed GitHub workflow, and verify that local and remote commits match. Record the commit and receipt in the Working Order.
3. At the end of each substantive pass, record the accepted scope, pending or failed gates, exact next action, and paused work. Keep one current Working Order. Retain superseded orders as history.
4. Open a new chat with the current General Order and Working Order. Have it verify the checkpoint before continuing. If a check requires another environment, record what evidence is missing and how to obtain it.

## Execution-interface continuity — documented November 29, 2026

The [side-by-side execution comparison](EXECUTION_METHODS.md) records the verified Classic owner-executed and Codex Local methods. Both share one General Order, one active Working Order, authoritative directories, supported SDK/adapters, explicit acceptance gates and the normal authorized Git checkpoint. Local access does not grant new engineering or deployment authority.

Use the existing production root and toolchain. Report restrictions instead of creating another root or service. Keep portable evidence even when no manual ZIP exchange is needed. Scope cleanup to exact owner-authorized material only after preservation and known-dependency checks. Retain provenance and the real stopped boundary. Public records must exclude private operating details and credentials, and must not claim novelty or capabilities beyond the measured workflow.
