# Xynoros/.github

What the Xynoros repositories share.

GitHub shows `SECURITY.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` in every
repository that has none of its own.

The organization requires `dco-required.yml` on every default branch, including
`kb-template`. The ruleset pins this workflow to a commit in this repository.
It calls the same sign-off check that repository CI uses. When updating the
check, advance the pin in the required workflow, then update the organization
ruleset and the policy in [admin](https://github.com/Xynoros/admin).

| File | What it does |
|---|---|
| `.github/workflows/dco-required.yml` | Runs the shared DCO check independently of each repository’s CI |
| `.github/workflows/dco.yml` | Every commit of a pull request is signed off by its author |
| `.github/labels.yml` | The labels every repository has, and no others. Pull requests and issues take their labels from it |
| `.github/workflows/labels.yml` | On a push to `main`, sets the labels of `.github/labels.yml` and deletes the rest |
| `.github/workflows/release-tag.yml` | A release runs only from a tag the release signer signed, on a commit `main` holds |

The pages and the workflows began as those of
[xynolog/.github](https://github.com/xynolog/.github) at `9d05a83`, which the
xynolog repositories use.
