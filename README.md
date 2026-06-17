# Workers Preview Alias Repro

Minimal reproduction for `wrangler versions upload --preview-alias` rejecting raw Workers Builds branch names that contain `/`.

## Reproduction

In Cloudflare Workers Builds, configure a non-production branch deploy command like this:

```bash
bunx wrangler versions upload --preview-alias "${WORKERS_CI_BRANCH}"
```

Use a branch name containing a slash, for example:

```text
chore/simplify-wrangler-deploy
```

Workers Builds exposes the raw branch name as `WORKERS_CI_BRANCH`, so Wrangler receives:

```bash
bunx wrangler versions upload --preview-alias "chore/simplify-wrangler-deploy"
```

## Actual Result

Wrangler rejects the alias:

```text
validation failures: invalid alias: chore/simplify-wrangler-deploy [code: 10021]
```

## Expected Result

Wrangler or Workers Builds should make this easier for branch preview deploys by either:

- sanitizing aliases consistently with generated branch preview URLs
- exposing a sanitized branch alias environment variable
- documenting the allowed alias format in the error message

## Workaround

```bash
ALIAS="$(printf '%s' "$WORKERS_CI_BRANCH" | tr '[:upper:]' '[:lower:]' | sed -E 's/[^a-z0-9_-]+/-/g; s/-+/-/g; s/^-+//; s/-+$//' | cut -c1-63)" && bunx wrangler versions upload --preview-alias "${ALIAS:-preview}"
```

## PR Reproduction Branch

This PR intentionally uses a slash-containing branch name: chore/simplify-wrangler-deploy.

