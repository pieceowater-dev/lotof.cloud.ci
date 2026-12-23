# lotof.cloud.ci

Shared GitHub Actions and CI decisions for the LOTOF repositories. This repository is public so that every service repository can reference its actions.

## Contents

```
.github/workflows/service.yml             reusable pipeline of a service: build, publish, deploy (pinned by SHA)
.github/actions/update-state/action.yml   composite action that deploys by bumping an image tag
docs/adr/0001-graphql-as-the-gateway-api.md   architecture decision record on the gateway API
```

## `service.yml` reusable workflow

The whole pipeline of a service in one place. A service's `.github/workflows/ci.yml` only calls it:

```yaml
name: Build, Publish & Deploy
on:
  push:
    branches: [ "main" ]
    paths-ignore: [ 'docs/**', '**.md' ]   # notes only: nothing to build
concurrency:
  group: ci-${{ github.repository }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  ci:
    uses: pieceowater-dev/lotof.cloud.ci/.github/workflows/service.yml@<full commit sha>
    permissions:
      contents: read
      packages: write
    secrets: inherit
```

Inputs: `build-args` (public `KEY=value` lines, e.g. the web client's site URL) and `timeout-minutes` (default 20).

- **Pinned on both sides.** The caller names a full commit SHA of this repository; inside, `update-state` and every third-party action are pinned by SHA too. A commit here, a moved upstream tag or a bad action release changes nothing in a service until that service moves its pin. To roll out a change of `service.yml`: commit it here, then move the pin in each service (one line; a pin-only commit may carry `[skip ci]` and take effect with the next real push).
- **Checks live in the Dockerfile** (`go vet`, `go test` before `go build`; the npm checks for the web client), so an image that fails them is never pushed, and the same checks run in a local `docker build`.
- **Only `main` deploys:** there is one environment. The build job also runs in the caller's `main` environment, because some repositories keep `GH_PRIVATE_PKG_PAT` there.
- Secrets: `GH_PRIVATE_PKG_PAT` (read access to the private Go modules, passed to BuildKit as a secret file) and `STATE_REPO_SSH_KEY` (in the `main` environment).

## `update-state` action

Rewrites the image tag of one service in the GitOps overlay repository, which makes ArgoCD roll it out (see `lotof.cloud.state` and `lotof.cloud.state.main`).

What it does:

1. Writes the SSH key to a throwaway directory (never to the runner's home; the self-hosted runner is a persistent machine) and uses it for git. The `github.com` host keys are pinned as GitHub publishes them and checked strictly; when GitHub rotates a key, update them from `api.github.com/meta`.
2. Branches without an environment (anything but `main`) stop here with a notice: the image is published, nothing is deployed.
3. Clones `git@github.com:<owner>/lotof.cloud.state.<branch>.git`. Branch `main` maps to `lotof.cloud.state.main`.
4. If `<repo-name>/` has neither `kustomization.yaml` nor `patch.yaml` there, it prints a notice and exits successfully (the `lotof.sample.*` templates build an image nobody deploys).
5. Sets `newTag: "<short-sha>"` (first 7 characters of the commit) in `<repo-name>/kustomization.yaml`; the older layout without it gets the `image:` line of `patch.yaml` replaced instead.
6. Exits quietly if nothing changed; otherwise commits "Update image for <repo> to <sha>" and pushes. When the push is rejected because other services deployed at the same moment it rebases and retries up to five times, then fails.

### Inputs

| Input | Required | Meaning |
|---|---|---|
| `repo-name` | yes | Name of the service repository (directory name in the state repo) |
| `commit-sha` | yes | Full commit SHA that was built |
| `branch` | yes | Environment branch; selects the state repository (`main` -> `lotof.cloud.state.main`) |
| `ssh-key` | yes | Private deploy key with write access to the state repository |

### Usage

```yaml
deploy:
  runs-on: self-hosted
  needs: build-and-push
  environment: ${{ github.ref_name }}
  steps:
    - name: Update state repo
      uses: pieceowater-dev/lotof.cloud.ci/.github/actions/update-state@<full commit sha>
      with:
        repo-name: ${{ github.event.repository.name }}
        commit-sha: ${{ github.sha }}
        branch: ${{ github.ref_name }}
        ssh-key: ${{ secrets.STATE_REPO_SSH_KEY }}
```

The secret `STATE_REPO_SSH_KEY` must exist in the `main` environment of each service repository.

## Conventions of the service pipelines

The service repositories (`*.gtw`, `*.msvc.*`, `pages.edge`, `web.client`) share the same shape: check, build and publish the image to ghcr, then deploy through `update-state`, which is what `service.yml` does. They run on a single self-hosted runner, so a newer push cancels the older run of the same branch (`concurrency` with `cancel-in-progress`); pushes that change only notes (`docs/`, Markdown) do not start a build (`paths-ignore`), and other documentation-only commits should carry `[skip ci]`. The library `lotof.lib.gossiper` runs its checks on GitHub-hosted runners and auto-tags releases.

## Architecture decisions

`docs/adr/0001-graphql-as-the-gateway-api.md` proposes (status: proposed) that the gateways keep GraphQL (typed client generation, no N+1 by construction, subscriptions where needed) and records what it costs (generated code volume, flat one-RPC-per-field resolvers).

## Licence

MIT
