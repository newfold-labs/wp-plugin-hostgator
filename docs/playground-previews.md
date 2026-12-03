# Playground previews and GitHub Pages

Every open, non-fork pull request gets a **WordPress Playground preview**: a plugin ZIP built from the PR, served from GitHub Pages, and a PR comment with a one-click Playground link. Code coverage reports are served from the same Pages site.

## Where things live

| What | URL / path |
|------|------------|
| Index of all open previews (newest PR first) | `https://newfold-labs.github.io/wp-plugin-hostgator/previews/` |
| A PR's preview ZIP | `https://newfold-labs.github.io/wp-plugin-hostgator/previews/pr-<N>/<commit7>/hostgator-pr-<N>.zip` |
| Code coverage report | `https://newfold-labs.github.io/wp-plugin-hostgator/phpunit/html/` |
| Source of everything above | the **`gh-pages`** branch |

`gh-pages` is the single source of truth. Workflows commit to it, then publish the **whole branch** to Pages with `pages-publish.yml`. The Pages source setting stays **GitHub Actions**: commits pushed with `GITHUB_TOKEN` never trigger a branch-based Pages build, so "Deploy from a branch" would not work.

`gh-pages` layout:

- `previews/pr-<N>/<commit7>/hostgator-pr-<N>.zip`: one folder per open PR, holding only its latest build. A new path per commit means the Pages CDN never serves an old build under a new URL.
- `previews/index.html`: generated on every publish; not committed.
- `phpunit/` and `<40-char sha>/`: code coverage, written by `codecoverage-main.yml` (reusable workflow in `newfold-labs/workflows`).

## Workflows

### `playground-preview.yml` (PR opened / synchronize / reopened / ready for review)

1. **Build preview ZIP** (`build-preview`): builds the plugin exactly like `upload-asset-on-release.yml` (Node 20.x, `composer install --no-dev`, `npm install --legacy-peer-deps`, `npm run build`, rsync with `.distinclude` / `.distignore`). The ZIP has the same single `wp-plugin-hostgator/` root folder as a release ZIP. A safety check fails the build if `.env`, `auth.json`, `.npmrc`, keys, `.git`, `node_modules` and similar end up in the package (third-party files under `vendor/` only warn). This job runs PR code, so it is read-only.
2. **Commit preview ZIP to gh-pages** (`stage-preview`): replaces `previews/pr-<N>/` with the new ZIP and pushes. It uses a sparse, shallow checkout, starts from the latest `gh-pages` on each attempt and retries up to 5 times if another workflow pushed first. It runs no PR code, so it is the only job with `contents: write`. It does not trust names from the build job: the file name is rebuilt from the validated PR number. Credentials are not persisted in the checkout.
3. **Publish GitHub Pages** (`publish-pages`): calls `pages-publish.yml`.
4. **playground-preview**: waits until Pages serves this exact build (sha256 match), then adds or updates the PR comment with the Playground link. The job key is kept for required checks.
5. **Playwright @env-any (Playground)**: runs `@env-any` Playwright specs against the preview build (see [testing.md](testing.md)). It uses the ZIP from this run's build artifact, not GitHub Pages, so it starts right after step 1 and a Pages problem cannot fail it.

A newer push to the same PR cancels the older run (`playground-preview-<N>` concurrency group).

### `pages-publish.yml` (reusable; also `workflow_dispatch`)

Checks out `gh-pages`, builds `previews/index.html`, removes `.git`, checks the site size (warns at 800 MB, fails at 1 GB, the Pages limit), uploads and deploys. It retries the deploy once to work around [actions/deploy-pages#451](https://github.com/actions/deploy-pages/issues/451).

- Runs one at a time repo-wide (`github-pages-publish-<repo>`). GitHub keeps only one pending run, so a superseded publish shows as **cancelled**. That is expected: the newer publish includes everything already on `gh-pages`, and the preview workflow carries on and waits for it.
- Called by every workflow that writes to `gh-pages`: `playground-preview.yml`, `playground-cleanup.yml`, `codecoverage-main.yml` (after the coverage report is committed, non-fork runs only) and `codecoverage-cleanup.yml` (after a cleanup job succeeds). Commits pushed with `GITHUB_TOKEN` trigger no workflows, so each writer publishes for itself.

### `playground-cleanup.yml` (PR closed)

Removes `previews/pr-<N>/` from `gh-pages` and republishes. It shares the PR's concurrency group, so closing a PR cancels a preview run still in progress.

## Common tasks

- **Re-create a PR's preview:** re-run the **WordPress Playground Preview** workflow for the PR (or push a commit). A re-run uses the workflow file from the original run; after changing these workflows, push a commit (or comment `@dependabot rebase`) to run the new version.
- **Republish the site** (for example after editing `gh-pages` by hand): run **Publish GitHub Pages** from the Actions tab (`workflow_dispatch`).
- **A preview link 404s:** check that the PR's latest **Commit preview ZIP to gh-pages** and **Publish GitHub Pages** jobs succeeded, then re-run the workflow.
- **Site size warning:** stale coverage folders are removed by **Code Coverage Cleanup**; closed PR previews by `playground-cleanup.yml`. `gh-pages` history is squashed weekly by the coverage cleanup.

## Settings this relies on

- Plugin folder name `wp-plugin-hostgator`, hardcoded as `PLUGIN_NAME` in `playground-preview.yml` (matching `upload-asset-on-release.yml`; this repo has no `PLUGIN_NAME` variable).
- Pages source: **GitHub Actions**.
- The `github-pages` environment's deployment branch rule must allow PR refs, `main` (coverage on push to `main`), and the branch `workflow_dispatch` runs from.
- Until these workflows are on `main`, pull requests that target `main` (release PRs) still run the old preview workflow, which publishes a site containing only that PR's ZIP. The next publish from a PR to `develop` restores everything.
