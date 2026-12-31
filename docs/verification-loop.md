# Verify the changed user path

Start with the repository's existing launch commands and checks. Run the
changed UI, CLI, API, or library call, then inspect its resulting state and
relevant side effects. Tests and reviews complement this check.

1. Identify the tested revision, environment, and working-tree changes.
2. Run relevant formatting, compilation, lint, and behavior checks.
3. Exercise the changed action and inspect the result. For visual behavior,
   retain a captioned screenshot or short recording with synthetic data.
4. Name mocks and important unrun steps. A source test, local journey,
   production-data snapshot, merge, deployment, and live use prove different things.
5. Stop task-created processes and remove clean integrated temporary branches
   and worktrees. Preserve dirty, unmerged, and other-owned work.

Use the [default PR template](../pull_request_template.md) to summarize what
changed, what ran, and what remains unverified. A small change needs no second
evidence template, process record, or review gate.

See [review and merge guidance](code-review.md) for how checks and reviews
interact with merging.
