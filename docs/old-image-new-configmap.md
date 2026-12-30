# Why a Kubernetes rollback can bring back the old image with the new configuration

Imagine a checkout service that reads `PRICE_FORMAT` from a ConfigMap at startup. The old application accepts `decimal`. A release changes the value to `minor_units` and deploys a new parser. The first request after rollback fails, even though the previous image is running.

The useful question is what a **fresh Pod** of the previous revision would read right now. A surviving old Pod can give a misleading answer.

## Work through the failure offline

The old Deployment template contains this fragment. Both releases refer to the same ConfigMap by name.

```yaml
env:
  - name: PRICE_FORMAT
    valueFrom:
      configMapKeyRef:
        name: checkout-settings
        key: price-format
```

Predict the value in each process after the configuration update. Assume no other source overrides the variable.

| Process | When it started | Value | Result in this example |
|---|---|---|---|
| Old image A, surviving Pod | Before the update | decimal | Can parse its original input |
| New image B | After the update | minor_units | Understands the new format |
| Old image A, replacement Pod | After rollback | minor_units | Rejects the setting |

Kubernetes [rolls back the Pod template](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment). The template retains the reference by name. [Environment variables sourced from ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically) stay fixed in running processes. Mounted files and applications that watch the API have different update behavior.

## Check the reference without dumping values

For a live review, confirm the approved context, namespace, Deployment and retained revision first. These optional reads use synthetic names. Keep outputs private. Revision details can include literal environment variables.

```sh
kubectl --context CONTEXT -n NAMESPACE rollout history deployment/checkout --revision=42
kubectl --context CONTEXT -n NAMESPACE get configmap checkout-settings \
  -o custom-columns='NAME:.metadata.name,VERSION:.metadata.resourceVersion'
```

Compare the reference in the retained template with the release manifest. Ask the configuration owner to compare the current content against the approved version in a restricted environment. A resource version alone cannot tell you what a particular process loaded. Missing revision history or an unavailable configuration snapshot leaves the comparison open.

## Prove the recovery path before moving traffic

1. In isolation, start image A with a copy of the current non-sensitive fixture. Verify that the application rejects the unsupported setting. If it silently accepts it, check the amount it calculates.
2. Repeat with the approved decimal fixture and a test order for 12.34. For this two-decimal currency, the test provider must receive exactly 1234 minor units once. Disable real payments and background consumers.
3. Check records and messages already written by B. If A cannot read them, hold the rollback even if the startup check passes. Escalate to the data owner for a compatible repair.
4. Identify every other consumer of the shared ConfigMap before considering a change. For the next release, bind each image to a retained, versioned configuration and test the pair from a cold start.

Add the image digest, configuration revision, test amount and decision owner to the [rollback record](../rollback-evidence-template.md). If the configuration matches but checkout still fails, [compare requests by revision](rollback-when-pods-are-ready.md). For controller-specific recovery steps, see the [SteadyOps Kubernetes rollback checklist](https://steadyops.best/articles/kubernetes-rollback-checklist-for-production-deployments/).
