# Review and merge a pull request

Use the [default PR template](../pull_request_template.md) for the summary,
checks, and remaining gaps. The product repository owns its behavior, checks,
and release rules.

Automated reviewers such as CodeRabbit are advisory. Repository overrides can
change effective review settings. This `.github` repository supplies the
default PR template; its own `.coderabbit.yaml` does not configure other
repositories.

Run the relevant local checks, fix reproducible defects, and explain false
positives with the exact PR file list or diff. Check covered commits before
claiming bot review. Skipped, paused, or incomplete reviews are not passes.
Checked work can merge under the repository's rules without bot approval.

Source changes and fixes stay with the accepting source owner. Preserve
unfinished work and its last useful check before handing work off.

See [verification](verification-loop.md) for the evidence boundary.
