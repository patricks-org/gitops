# platform/policies

Kyverno policies (cluster-scoped), synced by the `platform-policies` Argo CD Application
(`argocd/platform-policies.yaml`). Only `*.yaml` files are applied.

An `ImageValidatingPolicy` for namespaces `dev`, `stage`,
`prod` and `preview-*` requiring the golden-path cosign signature and SLSA provenance
(issuer `https://token.actions.githubusercontent.com`, subject pinned to
`patricks-org/platform-pipelines/.github/workflows/java-service.yml@refs/tags/v2`); prod
additionally requires provenance from `refs/heads/main`. Audit first, then Deny.

- `golden-path-images.yaml`: dev, stage, prod. Fails closed.
- `golden-path-previews.yaml`: `preview-pr-*`. Same checks minus the prod main rule; fails open
  on evaluation errors.
- Break-glass: [`../break-glass/`](../break-glass/) (not synced).
