# hamelatoire-plugins/.github

The organization's shared files. Each file under `sync/` is the one copy of a file that every
plugin repository carries; `.github/sync.yml` maps it to its path in the repositories it goes to.

## Changing a shared file

1. Edit it under `sync/` and merge to `main`.
2. The **Sync shared files** workflow opens a pull request in each repository whose copy differs
   (branch `repo-sync/.github/...`, commit prefix `chore(sync):`).
3. Those pull requests carry no `release:*` label, so merging them doesn't release anything.

Don't edit a synced file in a plugin repository: the next sync overwrites it.

## Adding a file or a repository

- New shared file: add it under `sync/` and add a `source`/`dest` pair to `.github/sync.yml`.
- New plugin repository: add `hamelatoire-plugins/<name>` to the `repos` list in `.github/sync.yml`.

## Token

The workflow signs in as the release bot GitHub App (org secrets `RELEASE_BOT_APP_ID` and
`RELEASE_BOT_PRIVATE_KEY`). The App needs Contents, Pull requests and Workflows set to read and
write, installed on all repositories of the organization.
