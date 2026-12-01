# context-canvas-check contributor instructions

## Repository quick reference

Check whether Claude Code configuration applies as intended. TypeScript / pnpm CLI and MCP plugin.

- **Layout.** packages/core implements checks and packages/cli builds the CLI. The private monorepo exports this tree. Coordinate changes with its oss/ source.
- **Local setup and validation.** `pnpm install --frozen-lockfile`, `pnpm typecheck`, `pnpm test`, `pnpm build`. For source changes, commit the rebuilt plugin bundle under `packages/cli/plugin/bin/` as specified in CONTRIBUTING.md. Confirm any additional checks for the affected path in existing instructions and CI.
- **Delivery.** CLI/plugin distribution. Hosted runtime unconfirmed.
- **Jira.** Project CC (public export of Context Canvas).
- **Notion.** Canonical project page unconfirmed. Follow the issue’s context link or resolve it with the owner.

## Portfolio engineering workflow

Maintainers record the adopted standards version and commit in [engineering-standards.lock](docs/engineering-standards.lock). Update the pin and any affected guidance together in a reviewed PR. Verify the release commit against the Jira release record before changing the pin.

The Jira and private Notion steps below apply to portfolio maintainers and their agents. External contributors and dependency bots can use public GitHub issues and the repository’s normal branch, commit and PR conventions. Maintainers handle any internal tracking.

**Resolve existing work first.** Before selecting new work, inspect active issues, open reviews and outstanding acceptance checks. Finish the smallest actionable blocker, verification, review or release step for an existing outcome first. Continue within the authorized scope until the outcome is delivered or a concrete access, physical-test or decision boundary stops progress. Treat a missing check as work to attempt before any handoff. Keep the acceptance criteria and human approval gates. Do not substitute a partial check for a full suite pass, or close work only to shorten the queue. When blocked, record what was attempted, the observed result and the exact next action. Search and update the existing issue before creating a new dependency. A necessary follow-up states why it cannot be completed within the current work.

**Capture actionable work.** When a conversation, review or delivery identifies a concrete next outcome, search Jira in the same interaction. Update the existing issue or create one in the owning project. Set the epic parent, accountable owner and business priority, then record the reason for that priority, an observable acceptance test and known dependencies. A triage owner resolves unclear ownership before execution. Recording backlog work does not authorize execution or publication. Return the issue link to the person who raised the work.

1. **Pick up the issue.** For substantive changes, read the Jira issue, its acceptance criteria, dependencies and linked Notion context. Read this file, applicable directory instructions, contribution notes and the affected implementation before editing. Confirm the intended outcome with the owner if requirements are missing. Keep product strategy, research and durable decisions in Notion, execution status in Jira and implementation history in GitHub.
2. **Claim a single line of work.** Check Jira status, open PRs, remote branches, `git status --short --branch` and `git worktree list`. Resume the existing issue branch when one exists. Coordinate a single writer per branch. For independent tasks, use separate branches and worktrees. Preserve other contributors’ uncommitted changes.
3. **Name and scope changes.** Branch from the intended base using `type/PROJECT-123-short-description`. Use `feature`, `fix`, `chore`, `docs`, `refactor` or `test`. Include the real Jira key in each commit message and PR title. Work through PRs. Follow local code style, scoped instructions and existing CI, release and merge policies.
4. **Verify and review.** Compare the diff with each acceptance criterion. Run the relevant repository checks and record exact commands, outcomes, skipped checks and reasons. In the PR link Jira and describe implementation, validation, residual risk and deployment or rollback considerations. Keep incomplete work in draft. Seek review and resolve failures before merge. Production actions require separate authorization.
5. **Protect sensitive data.** Use approved local environment or secret-store interfaces. Keep credentials, personal data and production payloads out of commits, logs, agent prompts, fixtures and handoffs. Use synthetic inputs. Keep private Notion content in its access-controlled workspace.
6. **Hand off explicitly.** Checkpoint and push the issue branch when authorized. Record owner, base, branch, head SHA, PR, completed criteria, verification, blockers and the next action in Jira. Release ownership before the next agent writes. The next agent fetches the recorded branch, verifies its SHA and checks the live diff, PR and CI before resuming.
7. **Close against evidence.** Update Jira when work starts, enters review or is blocked, using available project statuses. Mark Done only when the accepted scope has been implemented, verified and delivered under the repository's review/merge policy. Link the final PR and evidence. For a durable decision, record rationale, alternatives, owner and date in the relevant Notion page and link it from Jira.
