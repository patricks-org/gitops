# Break-glass

Two levels, both deliberately **outside GitOps**: break-glass has to work when Git, CI or
Argo CD is what's broken. Every use is followed by a PR that records it. Design: pipeline-lab
ADR 0019.

## 1. One workload: a `PolicyException`

When a specific image must run in an app namespace and can't pass `golden-path-images`
(a hotfix built outside the golden path, a vendor debug image):

```sh
sed -e "s|\${TICKET}|inc-1234|g" -e "s|\${NS}|prod|g" \
    -e "s|\${IMAGE}|registry.example/fix@sha256:...|g" \
    -e "s|\${EXPIRES}|$(date -u -v+4H +%Y-%m-%dT%H:%M:%SZ)|g" \
    exception.yaml.tmpl | kubectl apply -f -
```

Then label the pod (or the Deployment's pod template) `pipeline-lab/break-glass: inc-1234`.

- Kyverno only honours exceptions in the `policy-exceptions` namespace (cluster/values/kyverno.yaml),
  which only cluster admins can write.
- The exception matches one namespace, pods carrying the ticket label, and only the exact
  image. It expires on its own (`expiresAt`). Verified 2026-12-14: label missing, other
  image, other namespace, or expired → still denied.
- PolicyReports record the pod as `pass` with the exception named, so audits see it.
- Gotcha: `kubectl get/delete policyexception` resolves to the deprecated `kyverno.io/v2`
  kind. Use `policyexceptions.policies.kyverno.io`.

## 2. Everything: Kyverno or the registry is down

`golden-path-images` fails closed. If Kyverno can't evaluate (admission controller down, or
GHCR unreachable so signatures can't be fetched), no new pod starts in dev/stage/prod,
including scale-ups during the incident. Rekor and Fulcio are **not** runtime dependencies:
cosign v3 bundles carry their transparency-log inclusion proof.

The global switch is the chart's `features.forceFailurePolicyIgnore`:

```sh
helm upgrade kyverno kyverno/kyverno --version 3.10.0 -n kyverno --reuse-values \
  --set features.forceFailurePolicyIgnore.enabled=true
```

This turns every Kyverno policy fail-open until reverted. Verification *failures* still deny;
only "couldn't evaluate" admits. Revert as soon as the dependency is back.
