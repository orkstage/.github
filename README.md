# orkstage/.github

Organization defaults for every OrkStage repository:

| File | Purpose |
|---|---|
| [`profile/README.md`](profile/README.md) | The page shown at github.com/orkstage |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute, in any repository |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | Contributor Covenant 2.1, adapted |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Issue forms for bugs and feature requests |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | Pull request checklist |

GitHub uses these files for any repository in the organization that does not have its own file
of the same type. They only apply, and the profile only shows, while this repository is public.

This repository is generated from `scripts/polyrepo/org-dotgithub/` in the development
monorepo by `scripts/polyrepo/split.sh`.

## Zero-touch releases

Repositories that publish (orkstage-cli first) call `.github/workflows/zero-touch.yml` from a small
caller (`workflow-templates/zero-touch.yml`). On every push to `main` it reads the Conventional
Commits since the last stable `v*` tag (`scripts/release.mjs`): `feat` is a minor release, `fix`,
`perf`, `revert` and dependency updates are patch releases, `!` or a `BREAKING CHANGE:` footer is
major (minor while the version is 0.x), and `docs`, `ci`, `test` and `chore` release nothing.

1. A release is due: the flow opens `chore: release X.Y.Z` into `main` (version files only) and
   refreshes it on every push. It merges itself, once green, only in the release window: the daily
   run at 12:00 UTC or a manual run (Actions, Zero touch, Run workflow).
2. When `main`'s version is ahead of the last stable tag, the flow pushes `vX.Y.Z`. The tag runs the
   repository's own release workflows (binaries, images, crates.io, signing).

It is off until the owner opens two gates, so adding the caller cannot publish by surprise:

- **orkstage-bot**, a GitHub App of the organization. Merges and tags made with `GITHUB_TOKEN` start
  no workflow, so the flow acts as the app. Create it at
  github.com/organizations/orkstage/settings/apps/new (name `orkstage-bot`, webhook off, repository
  permissions Contents, Pull requests and Workflows: read and write; Metadata: read; only on this
  account), generate a private key, install it on the organization, then save the secrets:

  ```sh
  gh secret set ORKSTAGE_BOT_ID  --org orkstage --visibility all --body "<App ID>"
  gh secret set ORKSTAGE_BOT_KEY --org orkstage --visibility all < orkstage-bot.private-key.pem
  ```

- **`AUTO_RELEASE=true`** as a repository variable (`gh variable set AUTO_RELEASE --body true --repo
  orkstage/<repo>`), set per repository once its release pipeline and signing are ready.

Until both are set the flow only prints what is due as a notice. The repository also needs
"Allow auto-merge" on, and the app must be allowed to merge into `main` where a ruleset restricts it.
