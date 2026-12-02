# Agents

On-demand agents for software development. The coding and code review agents are available. A CI/CD agent is planned.

## Code review

Use [the review prompt](code-review/REVIEW.md) in Codex, Claude Code, Antigravity, or another assistant that accepts Markdown instructions. The same prompt works across projects and languages.

1. Open the target project in your assistant and attach or paste the review prompt. You can also tell the assistant to read it from an accessible copy of this repository.
2. Specify what to review and include the issue or acceptance criteria when available.
3. If the assistant cannot access the target checkout, paste the diff and relevant code or tests in the same conversation.

Example request:

> Use the attached review prompt to review my branch against main. The change should preserve the existing response format and add a new optional field. Inspect the relevant unit and integration tests and report your findings in chat.

The agent provides review comments and suggested fixes. Its report covers backward compatibility, language best practices, test evidence, and a final recommendation on a five-point scale.

## Coding

Use [the coding prompt](coding/IMPLEMENT.md) in Codex, Claude Code, Antigravity, or another assistant with access to the target checkout. Attach or paste the prompt and provide the ticket URL or its full text. Specify the target branch if it differs from the project's normal workflow.

> Use the attached coding prompt to implement issue #123 in this checkout. Run the applicable checks and open or update a PR against main.

The agent implements the ticket, validates the change, and prepares the PR or MR description. Publishing requires repository access and authorization. For independent review, give the review prompt the ticket and the resulting PR or exact commit range.
