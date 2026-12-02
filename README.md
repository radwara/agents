# Agents

On-demand agents for software development. This repository starts with the code review agent. Coding and CI/CD agents are planned.

## Code review

Use [the review prompt](code-review/REVIEW.md) in Codex, Claude Code, Antigravity, or another assistant that accepts Markdown instructions. The same prompt works across projects and languages.

1. Open the target project in your assistant and attach or paste the review prompt. You can also tell the assistant to read it from an accessible copy of this repository.
2. Specify what to review and include the issue or acceptance criteria when available.
3. If the assistant cannot access the target checkout, paste the diff and relevant code or tests in the same conversation.

Example request:

> Use the attached review prompt to review my branch against main. The change should preserve the existing response format and add a new optional field. Inspect the relevant unit and integration tests and report your findings in chat.

The agent provides review comments and suggested fixes. Its report covers backward compatibility, language best practices, test evidence, and a final recommendation on a five-point scale.
