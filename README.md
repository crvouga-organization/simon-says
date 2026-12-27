# Simon Says

Experimenting with redux-saga. I believe the game simon says is a perfect use case for redux-saga.

## Publishing

Pull requests build both container architectures with read-only repository
access. A push to the default branch publishes the multi-platform package to
`ghcr.io/<owner>/<repository>/web` with the job's short-lived token. Package
visibility is configured independently. Verify anonymous access separately
before using it for a public deployment.

Production uses the [shared hosting workflow](https://github.com/crvouga-organization/personal/tree/main/packages/infra/tofu/hosting) and a revision-tagged
image built from [hosting.json](hosting.json). [Deploy](.github/workflows/deploy.yml)
calls it on the default branch. The separate multi-platform package is independent
of the production release.
