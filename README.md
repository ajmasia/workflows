# workflows

Reusable GitHub Actions workflows.

## deploy-image

Builds the repo's `Dockerfile`, pushes it to `ghcr.io/<owner>/<repo>/app:<commit>`, deploys it in Coolify and
checks that the site serves the new commit.

```yaml
name: deploy

on:
  push:
    branches: [main]

concurrency:
  group: deploy
  cancel-in-progress: false

permissions: {}

jobs:
  app:
    permissions:
      contents: read
      packages: write
    uses: ajmasia/workflows/.github/workflows/deploy-image.yml@v1
    secrets: inherit
```

The app must:

- have a `Dockerfile` at the root that takes the build argument `COMMIT`;
- serve that value, and nothing else, at `/version`.

The repo needs the variable `DEPLOY_ENABLED` set to `true` (until then the image is pushed but not deployed)
and an environment `production` with:

| Kind | Name |
|---|---|
| Secret | `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET`, `COOLIFY_API_TOKEN` |
| Variable | `COOLIFY_API_URL`, `COOLIFY_APP_UUID`, `APP_URL` |
