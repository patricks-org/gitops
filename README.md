# gitops

Desired state for the pipeline-lab local cluster (`pipeline-lab/cluster/`), reconciled by
Argo CD. Git is the only way to change what runs.

## Layout

```
argocd/                         synced by the `root` app-of-apps (pipeline-lab/cluster/bootstrap)
  apps-appset.yaml              git directory generator: apps/*/overlays/{dev,stage,prod} -> <app>-<env>
  previews-appset.yaml          pullRequest generator: labelled PRs -> sample-java-app1-pr-<n>
  platform-policies.yaml        Application syncing platform/policies/
apps/<app>/
  base/                         Deployment + Service (non-root, read-only root fs, probes)
  overlays/dev|stage|prod/      namespace, replicas, image digest
  overlays/preview/             PR previews; image and namespace set by the ApplicationSet
platform/policies/              Kyverno policies (M6)
.github/workflows/
  validate.yml                  kustomize + kubeconform every overlay, actionlint
  promote.yml                   workflow_dispatch: copy a digest to the next env and open a PR
```

Adding an app is adding `apps/<app>/{base,overlays/...}`; the ApplicationSet picks it up.

## Promotion is a PR

Images are identified by digest only, never by tag, and are built once:

1. **dev**: a merge to the app's `main` opens a PR here bumping
   `apps/<app>/overlays/dev/kustomization.yaml` (the platform `gitops-bump` workflow).
2. **stage / prod**: run *promote* (Actions → promote → Run workflow, or
   `gh workflow run promote.yml -f app=sample-java-app1 -f from=dev -f to=stage`). It copies
   the digest from the previous env into the next one on branch `promote/<app>-<to>` and opens
   (or updates) a PR. If the target already has that digest it exits without changes.
3. Merging the PR is the deployment: Argo CD polls `main` every ~60s and syncs.

**Rollback** is `git revert` of the promotion commit (or "Revert" on the merged PR) and merging
that. Argo CD puts the previous digest back; nothing is rebuilt or re-pushed.

Bump and promote PRs are opened by the gitops GitHub App (org variable `GITOPS_APP_CLIENT_ID`).
Its private key is never a repo or org secret: it is `GITOPS_APP_PRIVATE_KEY` in a main-only
environment, `gitops-bump` in each app repo and `gitops-promote` here, so no branch workflow can
read it (pipeline-lab ADR 0020). Why an App at all? Two reasons: the org doesn't allow Actions to create PRs with
`GITHUB_TOKEN`, and events created with `GITHUB_TOKEN` never start workflows, so `validate`
would silently not run on them.

## PR previews

Label a `sample-java-app1` PR with `preview`. The golden path pushes the image tag
`pr-<number>-<head_sha>`; the `previews` ApplicationSet creates `sample-java-app1-pr-<n>` in
namespace `preview-pr-<n>` from `overlays/preview`, overriding the image and namespace through
`spec.source.kustomize`.

Teardown: the preview overlay includes a `Namespace` object, which kustomize's namespace
transformer renames to `preview-pr-<n>`. Because Argo CD manages the Namespace (instead of
`CreateNamespace=true`, which never deletes), closing the PR or removing the label deletes
the Application and its finalizer prunes the Namespace along with everything in it.

**Rate limit:** the generator polls the GitHub API anonymously every 300s. Anonymous calls are
limited to 60/hour per source IP, shared with anything else on the same IP (your `gh` CLI does
not count; it is authenticated). If previews stop updating, check the ApplicationSet status
for 403s. The escape hatch is a read-only fine-grained token in a Secret referenced by
`github.tokenRef`.

## Validate locally

From the pipeline-lab workspace (tools from mise):

```sh
for d in repos/gitops/apps/*/overlays/*/; do mise x -- kubectl kustomize "$d" >/dev/null && echo "ok $d"; done
```
