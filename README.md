# Xynoros/.github

The workflows the Xynoros repositories share. Each repository's CI calls them,
pinned by commit.

| File | What it does |
|---|---|
| `.github/workflows/dco.yml` | Every commit of a pull request is signed off by its author |
| `.github/labels.yml` | The labels every repository has, and no others. Pull requests and issues take their labels from it |
| `.github/workflows/labels.yml` | On a push to `main`, sets the labels of `.github/labels.yml` and deletes the rest |
| `.github/workflows/release-tag.yml` | A release runs only from a tag the release signer signed, on a commit `main` holds |

They began as those of [xynolog/.github](https://github.com/xynolog/.github) at
`9d05a83`, which the xynolog repositories use.
