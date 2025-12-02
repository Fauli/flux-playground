# Kustomize Components Reference

This document explains Kustomize Components for future reference. **This repository does not currently use components** because all resources (KeyVault + PrivateEndpoint + PrivateDnsZoneGroup) are always deployed together and are bundled in the base.

## What Are Components?

Components are reusable, **opt-in** building blocks that add functionality to Kustomize configurations. They're designed for features that some instances need but others don't.

## When to Use Components

| Scenario | Use Components? |
|----------|-----------------|
| Feature is always required | No - bundle in base |
| Feature is sometimes needed | Yes |
| Feature varies by environment | Maybe - consider overlays first |

**Good candidates for components:**
- Optional monitoring/observability
- Debug sidecars (dev only)
- Optional RBAC bindings
- Feature flags that vary per instance

**Not good candidates:**
- Private Endpoints (if always required)
- Diagnostic Settings (if always required)
- Core resource dependencies

## Component Structure

A component uses `kind: Component` instead of `kind: Kustomization`:

```yaml
# components/optional-feature/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component                            # <-- Different from Kustomization

resources:
  - extra-resource.yaml

patches:
  - path: add-sidecar.yaml
```

## How to Include a Component

Add to the `components:` field in your kustomization:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../base

components:                                # <-- Include optional features
  - ../components/debug-sidecar
  - ../components/extra-monitoring
```

## How to Exclude a Component

Simply omit it from the `components:` list. The resources and patches from that component won't be applied.

## Processing Order

1. Resources are loaded (base)
2. Components are merged (adds resources, applies patches)
3. Transformations apply (namePrefix, namespace, labels)
4. Replacements run last

## Example: Optional Debug Sidecar

```yaml
# components/debug-sidecar/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component

patches:
  - path: add-debug-container.yaml
```

```yaml
# components/debug-sidecar/add-debug-container.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: any-deployment
spec:
  template:
    spec:
      containers:
        - name: debug
          image: busybox
          command: ["sleep", "infinity"]
```

**Dev instance (with debug):**
```yaml
resources:
  - ../base
components:
  - ../components/debug-sidecar
```

**Prod instance (no debug):**
```yaml
resources:
  - ../base
# No components - cleaner production deployment
```

## Why This Repo Doesn't Use Components

In this repository, KeyVaults always need:
- The Vault itself
- A Private Endpoint
- A Private DNS Zone Group

Since these are **always deployed together**, they're bundled in the base rather than split into components. This is simpler and reduces the number of files.

**Rule of thumb**: If you'd never deploy one resource without the others, bundle them together. Use components only for truly optional features.
