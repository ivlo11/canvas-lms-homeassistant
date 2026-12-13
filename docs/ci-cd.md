# CI/CD

GitHub Actions checks every change and publishes releases. The workflows are in `.github/workflows/`.

## CI

`ci.yml` runs on pull requests, on pushes to `main`, and by hand. Its jobs:

| Job | What it checks |
|---|---|
| Python tests and lint | `uv sync --locked`, then `ruff check`, `ruff format --check` and `pytest --cov`. |
| Card tests and bundle | In `frontend/`: `npm run typecheck`, `npm test`, and `npm run check:bundle`, which fails when the committed bundle isn't a fresh build of the source. |
| Home Assistant validation | [hassfest](https://developers.home-assistant.io/blog/2020/04/16/hassfest/): the manifest, translations and services, as Home Assistant checks them. |
| HACS validation | [HACS's action](https://hacs.xyz/docs/publish/action/) for an integration repository. The brands check is skipped until the integration is in home-assistant/brands. |
| OpenSpec specs | `openspec validate --all --strict` on the specs and the open changes, with the CLI pinned to the version used locally. |
| End-to-end | `e2e.yml` runs the [end-to-end tests](e2e-tests.md) on each Home Assistant version in its matrix. |

The jobs run in three stages, and a failure stops the stages after it:

1. Python tests and lint, Card tests and bundle, and OpenSpec specs.
2. Home Assistant validation and HACS validation, once every stage 1 job passes.
3. End-to-end, once both validations pass.

A job that doesn't run because an earlier stage failed shows as skipped.

To require these checks before merging, add them to `main`'s branch protection in the repository settings.

## End-to-end tests

`e2e.yml` is called by CI and Release, and can be run by hand. Its matrix holds 2026.10.4, which has the custom element registry race, 2026.11.2, which doesn't, and `stable`, the newest Home Assistant release, so a release that breaks the card fails CI before the pins are updated. Run by hand, it takes an extra `ha_version`, to try a new Home Assistant release before adding it to the matrix. A failed job uploads the Playwright report and traces for 14 days.

## Releases

`release.yml` runs when a tag like `v0.2.0` is pushed:

1. It runs all of CI against the tagged commit.
2. It checks that the tag is `v` followed by the `version` in `custom_components/canvas_lms_edu/manifest.json`.
3. It zips `custom_components/canvas_lms_edu` as `canvas_lms_edu.zip` and creates a GitHub release with generated notes and the zip attached. A tag with a hyphen, such as `v0.2.0-beta.1`, makes a pre-release.

To release:

1. Set `version` in the manifest, and merge that to `main`.
2. Tag the merge commit and push the tag:

   ```bash
   git tag v0.2.0
   git push origin v0.2.0
   ```

HACS offers the new release to users from the tag. `hacs.json` doesn't set `zip_release`, so HACS still downloads the repository at that tag, not the zip.

## Dependency updates

`.github/dependabot.yml` opens one grouped pull request a week for each of: the workflows' actions, `frontend/` npm packages, `e2e/` npm packages, and the Python dev dependencies in `uv.lock`. CI checks each one. The Canvas client is pinned to a commit in both `pyproject.toml` and the manifest; a test fails if they differ, so a client update has to change both.

## Pushing workflow changes

Check workflow edits locally with `uv run actionlint`, from the dev dependencies. It also checks `run:` scripts when `shellcheck` is installed.

GitHub only accepts changes under `.github/workflows/` from a token with the `workflow` scope. If a push is refused for that, refresh the GitHub CLI login with the scope, or push over SSH:

```bash
gh auth refresh -h github.com -s workflow
```
