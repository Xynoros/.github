# Contributing

Changes reach `main` through a pull request. GitHub requires the organization’s
DCO workflow and any checks the repository specifies. Repositories with a
merge queue use it to squash the pull request into one commit.

## Sign off every commit

Use `git commit -s` to add your name and email to the commit message.

    Signed-off-by: Your Name <you@example.com>

By signing off you certify under the [Developer Certificate of Origin](https://developercertificate.org)
that you have the right to submit the change under the repository’s licence.

The DCO workflow checks each non-merge commit in your pull request against
its author’s name and email. For bot authors it checks the name, since their
sign-off and commit email addresses can differ. GitHub also requires sign-off
when you commit through its web interface.

To sign off your most recent commit, run `git commit --amend --no-edit -sS`.
This adds the sign-off and signs the commit. Amending changes the commit ID.

## Sign every commit

Commits to `main` must be signed (with GPG, SSH or S/MIME), so sign yours:
[GitHub's guide](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).

## Report a security problem privately

See [SECURITY.md](SECURITY.md).
