# Instructions for coding agents

## Before choosing an approach

1. Read the applicable instructions, local documentation, and working tree status. Preserve unrelated changes.
2. List open pull requests here and across the organization. Read relevant diffs and discussions. Check related repositories for existing implementations, interfaces, and deployment dependencies before deciding how to code.
3. Identify affected owners and overlapping work. Coordinate conflicts before editing. Report access gaps and ask for missing context if it affects the design.

## Repository boundaries

Own public contribution guidance and shared issue and pull request templates. Use generic examples and keep private repository details out of public files.

Keep application code in application repositories, infrastructure code in the infrastructure repository, and Helm charts in chart repositories. Split work across repositories when needed. Link dependent changes and explain rollout order without exposing private details in public.

## Record decisions

Create one `docs/decisions/<change-slug>.md` per change. Update that record as the work evolves. State the context, decision, reason, and consequences. Label each decision using the following categories.

- **Human — explicit response** records the question and the user's explicit choice in your own words. Never infer approval from silence.
- **Agent** identifies an independent choice or assumption. Explain the tradeoff.
- **Existing policy** names the rule or source that dictated the choice.

Summarize each decision under the same label in the pull request and link the record. Mark unused categories as none. Never paste private conversations, credentials, or sensitive data.

## Submit changes

- Use a short-lived branch from current `main`, the only integration branch. Sign every commit and verify the signature. Never push directly to an initialized `main`.
- Run applicable tests, lint, builds, and workflow checks before pushing. Document results, skipped checks, risks, and rollback steps. Monitor PR checks and address failures.
- Everyone must use a PR and resolve all review conversations. Obtain one independent approval on the current code. Request fresh approval after code changes.
- Only organization admins may bypass approval. Repository admin rights alone are insufficient. The exception never waives the PR or discussion requirements. Never assume permission to merge.
