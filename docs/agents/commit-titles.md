# Commit and Pull Request Titles

Use Conventional Commits for commit messages and pull request titles. The release workflow runs `googleapis/release-please-action@v5`, configured by `release-please-config.json` and `.release-please-manifest.json`. Release Please reads merged commit messages from `main`. This repository squash-merges pull requests, so the PR title becomes the release commit message.

## Format

```text
<type>(<optional-scope>)<optional-breaking-marker>: <imperative summary>
```

Examples:

- `feat(estimates): add pending estimate filters`
- `fix(auth): preserve the session after role updates`
- `docs: clarify local database setup`
- `refactor(customers): extract profile query`
- `feat(api)!: remove the legacy customer endpoint`

Use a scope when it clarifies the affected area, such as `auth`, `estimates`, `customers`, `api`, or `integrations`. Keep the summary concise, lowercase, and imperative. Do not end it with a period.

## Release impact

| Type or marker | Release Please effect |
|---|---|
| `fix:` | Patch release |
| `feat:` | Minor release |
| `feat!:` or a `BREAKING CHANGE:` footer | Breaking release |
| `docs:`, `chore:`, `ci:`, `test:`, `refactor:`, `perf:`, `build:`, `style:` | No release by themselves |

Before version 1.0.0, breaking changes follow this repository's `bump-minor-pre-major` setting and increment the minor version. After 1.0.0, they increment the major version.

For a breaking change, add `!` before the colon and explain the change in a `BREAKING CHANGE:` footer when additional migration detail is useful.

## AI agent instructions

1. Choose the type from the user-visible effect. Use `feat` for new functionality, `fix` for correcting behavior, and `docs` for documentation-only changes.
2. Add a short scope when it helps identify the affected module.
3. Write the summary in lowercase imperative form, such as `add estimate filters` or `handle expired sessions`.
4. Mark incompatible changes with `!` and include a `BREAKING CHANGE:` footer when explanation is needed.
5. Use the same Conventional Commit format for the final commit subject and PR title.
6. Do not use `release-as`, manually change the package version, or label a change `feat` or `fix` solely to force a release.

The PR title workflow validates the title. See [versioning.md](../versioning.md) for the `release-please-action@v5` workflow and versioning details.
