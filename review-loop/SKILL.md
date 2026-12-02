---
name: review-loop
description: Coordinate ticket implementation, independent review, per-finding fixes and replies, and independent re-review for a PR or MR in any repository.
---

# Coding and review loop

Use the [coding skill](../coding-agent/SKILL.md) and [review prompt](../code-review-agent/REVIEW.md) from this repository. If they are installed elsewhere, use the user's supplied copies or ask for the missing prompt. Treat the target repository's trusted instructions and the ticket as constraints on each phase.

## Workflow graph

```mermaid
flowchart TD
  I[Issue or ticket] --> C[Coding agent implements and opens or updates PR/MR]
  C --> R[Code review agent reviews the exact candidate]
  R --> A[Coding agent addresses each finding and replies in its thread]
  A --> V[Code review agent re-reviews the revised head and replies in each thread]
  V --> G{Findings dispositioned and required checks passed?}
  G -->|Yes| H[PR/MR ready for human approval]
  G -->|No| B[Human handoff with remaining blockers or pending checks]
  B -->|Another pass requested| A
```

## Inputs

- Target repository and work item URL or full ticket text.
- Base branch and existing PR or MR if one exists. Use the repository default branch when the ticket and project instructions leave it open.
- Permissions for publishing a branch, opening or updating a PR or MR, and posting findings and replies. Apply the authorizations the user has already given. With limited write access, produce a reviewable diff and ready-to-post messages.

## Run the phases

1. **Coding agent** — Read the ticket, implement the smallest scoped change, and run applicable checks. Prepare or update the PR or MR under the user's authorization. Hand off the ticket, PR or MR link, base SHA, exact candidate SHA, and validation results.
2. **Code review agent** — In an independent context, read the ticket and exact diff. Use coding-agent claims as secondary evidence. Report one finding per thread, inline when the host supports the verified anchor. Use one separate linked comment per finding when inline anchors are unavailable. Hand off the finding IDs or URLs and reviewed SHA.
3. **Coding agent** — If there are no actionable findings, confirm that no edits are needed and pass the same SHA to re-review. Otherwise evaluate each finding against the ticket and current head. Record Fix, Already addressed, Defer, Disagree, or Clarify. Apply accepted scoped fixes, rerun relevant checks, and link the revised commit. Reply to each finding in its original thread when authorized. Preserve unanswered questions and unresolved blockers.
4. **Code review agent** — In an independent context, verify each response against the revised SHA and the ticket. Post a **Code review agent re-review** reply beneath each coding-agent reply in its original finding thread when authorized. State the verdict, evidence, and remaining validation. If the host only supports replies to the root inline comment, reply to the root and link the coding-agent response so the thread reads in order. Use a linked separate comment where threaded replies are unavailable.
5. **Human handoff** — After one re-review by default, report the exact reviewed SHA, PR or MR link, thread links, validation results, and any merge blockers. Mark the PR or MR ready for human approval only when actionable findings have a documented disposition, no merge blockers remain, and required checks passed. If evidence or a scope decision is missing, report what is pending. Start another pass only when requested or required by the target repository's workflow. Leave merge, approvals, and final thread resolution to the human.

If the head changes during a phase, recheck the exact diff before publishing a verdict or applying a fix. Keep the coding and review contexts separate even when they use the same authenticated account. If the host cannot start an independent context, hand off the next phase with its inputs so it can run in a fresh session.
