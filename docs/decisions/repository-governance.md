# Repository governance

Contributors need a consistent review process and a way to distinguish user choices from agent judgment.

## Human — explicit response

- Who can bypass approval? Only organization admins, through a pull request. Require one independent approval, renewed after code changes, and resolve every review conversation.
- How should governance land? Initialize this empty repository with one signed governance commit. Use public defaults for six issue types and the PR template.
- Where should decisions live? Keep one record per change and summarize it in the PR so reviewers can trace each choice.

## Agent

Keep the instructions in a self-contained root file so an agent can read them before editing. Compare copies during policy updates because they can drift.

## Existing policy

Sign every commit. Keep application, infrastructure, and Helm chart changes in their owning repositories. Check open PRs and related repositories before choosing an approach.
