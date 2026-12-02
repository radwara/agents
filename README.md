# Agents

On-demand agents for software development. The coding and code review agents are available. A CI/CD agent is planned.

## Code review

Use [the review prompt](code-review-agent/REVIEW.md) in Codex, Claude Code, Antigravity, or another assistant that accepts Markdown instructions. The same prompt works across projects and languages.

1. Open the target project in your assistant and attach or paste the review prompt. You can also tell the assistant to read it from an accessible copy of this repository.
2. Specify what to review and include the issue or acceptance criteria when available.
3. If the assistant cannot access the target checkout, paste the diff and relevant code or tests in the same conversation.

Example request:

> Use the attached review prompt to review my branch against main. The change should preserve the existing response format and add a new optional field. Inspect the relevant unit and integration tests and report your findings in chat.

The agent provides review comments and suggested fixes. Its report covers backward compatibility, language best practices, test evidence, and a final recommendation on a five-point scale.

## Coding

The [coding skill](coding-agent/SKILL.md) implements one ticket using the language, supported versions, and toolchain of the affected component. It also supports changes spanning multiple languages.

Copy `coding-agent/SKILL.md` into the target project at the path below. Keep `coding` as the installed skill folder name. Codex and Antigravity can share one project copy.

| Assistant | Path in the target project | On-demand invocation |
| --- | --- | --- |
| Codex | `.agents/skills/coding/SKILL.md` | `$coding Implement issue #123.` |
| Claude Code | `.claude/skills/coding/SKILL.md` | `/coding Implement issue #123.` |
| Antigravity | `.agents/skills/coding/SKILL.md` | `/coding Implement issue #123.` |

[Codex skills](https://learn.chatgpt.com/docs/build-skills) · [Claude Code skills](https://code.claude.com/docs/en/skills) · [Antigravity skills](https://antigravity.google/docs/skills)

For another assistant, attach or paste the full [skill file](coding-agent/SKILL.md) as instructions. Give the assistant access to the target checkout and provide the ticket URL or its text. Specify the target branch and authorize publishing when you want a PR or MR opened or updated.

For independent review, give the review prompt the ticket and the resulting PR or exact commit range.

To address review feedback, provide the ticket and the PR or MR, or paste the review comments. For example:

> Use the coding skill to address the review comments on PR #42 against issue #123. Explain your decision for each comment and rerun the affected checks.

## Work a pull request with both agents

Run the reviewer and coding skill in separate sessions or agent contexts. Give the reviewer the ticket and PR or MR and authorize posting if you want a separate comment for each finding. Inline comments are preferred where the host supports diff anchors. Give the coding agent the same ticket and the original thread links, and authorize publishing fixes and replies when desired. Each finding gets its own response with the decision, evidence, and validation. Give the reviewer the revised head for an independent re-review.

Comment authorship follows the authenticated account used by each session. Separate GitHub or GitLab identities require separate authorized accounts.

## Review loop

Use [the review-loop skill](review-loop/SKILL.md) to coordinate a ticket from implementation through independent re-review. The graph shows the handoff after each phase. The same loop works with GitHub PRs, GitLab MRs, or a patch and a written review.

To install it in a target project, copy `review-loop/SKILL.md` to `.agents/skills/review-loop/SKILL.md` for Codex or Antigravity, or `.claude/skills/review-loop/SKILL.md` for Claude Code. Supply the coding skill and reviewer prompt from this repository, either as attached files or accessible paths. You can also attach all three files to an assistant that accepts Markdown instructions.

> Use the review loop for issue #123 in this checkout. Open a PR against main, post independent findings inline, address them individually, and add a re-review reply in each original thread.
