# Xynoros/.github

What the Xynoros repositories share.

Xynoros implements the services that run Xynolog knowledge bases and provides
their launcher. Xynolog maintains the language-neutral protocol and
multi-language SDKs; Recontextualize builds the desktop clients. This
organization's workflows, labels, and community files apply to Xynoros
repositories only.

GitHub shows `SECURITY.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` in every
repository that has none of its own.

Each repository's CI calls the workflows, pinned by commit.

| File | What it does |
|---|---|
| `.github/workflows/dco.yml` | Every commit of a pull request is signed off by its author |
| `.github/labels.yml` | The labels every repository has, and no others. Pull requests and issues take their labels from it |
| `.github/workflows/labels.yml` | On a push to `main`, sets the labels of `.github/labels.yml` and deletes the rest |
| `.github/workflows/release-tag.yml` | A release runs only from a tag the release signer signed, on a commit `main` holds |

The pages and workflows were adapted from
[xynolog/.github](https://github.com/xynolog/.github) at `9d05a83`. Xynolog and
Recontextualize maintain their own organization files and workflows.
