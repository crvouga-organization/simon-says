# Simon Says

Experimenting with redux-saga. I believe the game simon says is a perfect use case for redux-saga.

## Publishing

Pull requests build both container architectures with read-only repository
access. A push to the default branch publishes the multi-platform package to
`ghcr.io/<owner>/<repository>/web` with the job's short-lived token. Package
visibility is configured independently. Verify anonymous access separately
before using it for a public deployment.

Production still uses the revision-tagged Docker Hub image built by the
Deploy workflow. The same build publishes the existing Docker Hub latest
tag. Neither Docker Hub path requires access to GitHub Packages.
