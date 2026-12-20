# Utility tariff data

Rules for AI assistants working in this repository. `AGENTS.md` is a symlink to this file.

## What this is

Published tariff data as JSON. It is written by the sync in the `utility-tariffs` project, not by hand. The code, format rules and checks live there.

## Rules

- A published revision does not change. A price change is the next numbered file.
- Do not edit a tariff file or an index by hand unless you are highly confident in the figures and name their source. Ask when unsure. Indexes are rebuilt by the build script, never edited.
- Prices must be recent: a plan with old prices must not show as current.
- Never merge a pull request, push to `main`, run a release or publish workflow, or push a tag. The maintainer does these. Merge and release only on green CI for that exact commit, and check CI on `main` after a merge.
- Never rebase, amend or force-push a branch that has an open pull request. To take changes from `main` or a lower branch, merge it in with a merge commit.
- Related pull requests in this repository are one native stack: each is based on the one below it, and the bottom one is based on `main`. Branch from the top of the open stack. Merge commits, never squash, so a stack stays mergeable.
- Work that is ongoing or unfinished has a GitHub issue in the repository it touches. Link it from the pull request and keep its checklist current. Do not leave what remains only in a draft or a chat.
- Backwards compatibility is a high priority. An existing install must keep working after any change. A change that would break one needs a new major version, and stored data and published formats stay readable by installs that never update.
- Actions minutes cost money. Do not start a workflow run, or ask for one, without local proof that the change works. Say which local checks you ran.
- Never write a Claude or AI footer, a session link, "Generated with" text or a `Co-Authored-By` line in a commit, pull request, issue or comment, and add no attribution line or hidden marker that this repository does not already ask for. A tool or server may add one on its own posts: tell the maintainer, who removes it.
- This repository is public. Do not name other comparison sites, competing integrations or where an idea came from in code, docs, issues, pull requests or commits. Keep strategy and investigation notes out of it.
