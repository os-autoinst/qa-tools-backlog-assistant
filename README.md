# QE Tools Backlog Status

[![Backlog Status](https://img.shields.io/github/actions/workflow/status/os-autoinst/qa-tools-backlog-assistant/backlog_checker.yml?label=backlog)](https://os-autoinst.github.io/qa-tools-backlog-assistant/)

This is the dashboard for [QE Tools](https://progress.opensuse.org/projects/qa/wiki/Tools).

Implemented using [openSUSE/backlogger](https://github.com/openSUSE/backlogger).

See https://os-autoinst.github.io/qa-tools-backlog-assistant/

## Role views

The links below cut open pull requests by role. Four of them are personal views and
deliberately unscoped: a personal view should cover every repository you work in,
not only the ones listed in `queries.yaml`, and it then needs no update when that
list changes. Watching a repository does not feed them; `author:@me` and
`reviewed-by:@me` do.

- [My PRs with an outstanding change request](https://github.com/pulls?q=is%3Apr%20is%3Aopen%20author%3A%40me%20review%3Achanges_requested%20-is%3Adraft%20sort%3Aupdated-asc)
- [My PRs with an approval](https://github.com/pulls?q=is%3Apr%20is%3Aopen%20author%3A%40me%20review%3Aapproved%20-is%3Adraft%20sort%3Aupdated-asc)
- [PRs I reviewed that still need an approval](https://github.com/pulls?q=is%3Apr%20is%3Aopen%20reviewed-by%3A%40me%20-review%3Aapproved%20-is%3Adraft%20sort%3Aupdated-asc)
- [My drafts](https://github.com/pulls?q=is%3Apr%20is%3Aopen%20author%3A%40me%20is%3Adraft%20sort%3Aupdated-asc)
- [PRs in the QE repositories I have not reviewed and nobody approved](https://github.com/search?q=is%3Apr%20is%3Aopen%20-author%3A%40me%20-is%3Adraft%20-reviewed-by%3A%40me%20-review%3Aapproved%20repo%3Aos-autoinst/openQA%20repo%3Aos-autoinst/os-autoinst%20repo%3Aos-autoinst/os-autoinst-scripts%20repo%3Aos-autoinst/openqa-logwarn%20repo%3Aos-autoinst/os-autoinst-distri-openQA%20repo%3Aos-autoinst/openqa-trigger-from-obs%20repo%3Aos-autoinst/openqa_review%20repo%3Aos-autoinst/openqa_bugfetcher%20repo%3Aos-autoinst/baremetal_support%20repo%3AopenSUSE/Mojo-IOLoop-ReadWriteProcess%20repo%3AopenSUSE/qem-bot%20repo%3AopenSUSE/backlogger%20repo%3AopenSUSE/qem-dashboard%20repo%3AopenSUSE/git-sha-verify&type=pullrequests) — one of two views that need the repository scope.
- [PRs in the QE repositories with an approval and no change request](https://github.com/search?q=is%3Apr%20is%3Aopen%20-is%3Adraft%20review%3Aapproved%20repo%3Aos-autoinst/openQA%20repo%3Aos-autoinst/os-autoinst%20repo%3Aos-autoinst/os-autoinst-scripts%20repo%3Aos-autoinst/openqa-logwarn%20repo%3Aos-autoinst/os-autoinst-distri-openQA%20repo%3Aos-autoinst/openqa-trigger-from-obs%20repo%3Aos-autoinst/openqa_review%20repo%3Aos-autoinst/openqa_bugfetcher%20repo%3Aos-autoinst/baremetal_support%20repo%3AopenSUSE/Mojo-IOLoop-ReadWriteProcess%20repo%3AopenSUSE/qem-bot%20repo%3AopenSUSE/backlogger%20repo%3AopenSUSE/qem-dashboard%20repo%3AopenSUSE/git-sha-verify&type=pullrequests) — the second-review queue.

These views follow GitHub's review state, not whose turn it is. The re-review view
lists PRs you reviewed that still have no approval: approve once your points are
addressed, otherwise keep the change request. A change request stays until that
reviewer approves or dismisses it, and a later comment does not clear it, so a PR you
already updated stays in the first view while you wait for review, unless the
repository dismisses stale reviews on push. One approval is not merge readiness:
mergify needs two approvals plus green checks. The second-review queue lists PRs
that already have an approval and no outstanding change request, so only a second
approval is left to review; it says nothing about CI state, where a check can turn red
after an approval (3 of 11 on 2026-12-11), nor about blocking labels or merge
conflicts. The search index lags review
transitions by minutes; confirm a state with
`gh pr view <n> --repo <repo> --json reviewDecision`, not with these links.

Team-wide cuts need the repository scope to mean anything, so the two queues above
name it explicitly. The dashboard rows generate the same scope from `queries.yaml` and
add the `updated:<date>` cut.
