# Wiring Setup: How Values Flow from Instance to Resources

This document explains why the current structure exists and the Kustomize limitations that shaped it.

## The Problem

Each KeyVault instance needs to inject values (resource group, tenant ID, subnet, etc.) into multiple resources (Vault, PrivateEndpoint, PrivateDnsZoneGroup). Kustomize doesn't support variables natively, so we use **ConfigMap + Replacements**.

```
Instance Values → ConfigMap → Replacements → Resource Fields
```

The challenge: **Where should the replacements live?**

## What We Tried

### Attempt 1: Replacements in Base

Put all replacements in `bases/azure/keyvault/kustomization.yaml`.

```yaml
# bases/azure/keyvault/kustomization.yaml
replacements:
  - source:
      kind: ConfigMap
      name: instance-config      # Generated at instance level
      fieldPath: data.azureName
    targets:
      - select:
          kind: Vault
        fieldPaths:
          - spec.azureName
```

**Result: Failed**

```
Error: nothing selected by ConfigMap.[noVer].[noGrp]/instance-config.[noNs]:data.azureName
```

Replacements run at the level where they're defined. The base doesn't have access to `instance-config` because it's generated at the instance level.

### Attempt 2: External Replacements File

Create a shared `replacements.yaml` file and reference it from instances.

```yaml
# instances/keyvault-1/kustomization.yaml
replacements:
  - path: ../../../../../bases/azure/keyvault/replacements.yaml
```

**Result: Failed**

```
Error: security; file '.../replacements.yaml' is not in or below '.../instances/keyvault-1'
```

Kustomize v5+ security restrictions prevent referencing files outside the kustomization directory for `patches` and `replacements` paths.

### Attempt 3: Component for Replacements

Components CAN be referenced from outside the directory. Put replacements in a component.

```yaml
# components/azure/keyvault-wiring/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component

replacements:
  - source:
      kind: ConfigMap
      name: instance-config
      fieldPath: data.azureName
    targets:
      - select:
          kind: Vault
        fieldPaths:
          - spec.azureName
  # ... more replacements
```

```yaml
# instances/keyvault-1/kustomization.yaml
components:
  - ../../../../../components/azure/keyvault-wiring
```

**Result: Partially works**

ConfigMap-to-field replacements work. But cross-resource references fail:

```yaml
# This doesn't work in a component:
- source:
    kind: Vault
    name: keyvault              # Pre-transform name
    fieldPath: metadata.name
  targets:
    - select:
        kind: PrivateEndpoint
      fieldPaths:
        - spec.privateLinkServiceConnections.[...].name
```

The source selector uses `name: keyvault`, but after `namePrefix` is applied, the resource is named `dev01-kv1-keyvault`. The replacement can't find it.

## The Solution

Split replacements into two categories:

### 1. ConfigMap → Field Replacements (in Component)

These work because they source from `ConfigMap` by kind only (no name matching issues):

```yaml
# components/azure/keyvault-wiring/kustomization.yaml
- source:
    kind: ConfigMap
    name: instance-config       # Works: ConfigMap name is stable
    fieldPath: data.azureName
  targets:
    - select:
        kind: Vault
      fieldPaths:
        - spec.azureName
```

### 2. Cross-Resource References (in Instance)

These must stay at the instance level because they need to match resources by their **pre-transform** name and get their **post-transform** value:

```yaml
# instances/keyvault-1/kustomization.yaml
replacements:
  # PrivateEndpoint needs Vault's name (after namePrefix)
  - source:
      kind: Vault
      name: keyvault            # Matches pre-transform name
      fieldPath: metadata.name  # Gets post-transform value: dev01-kv1-keyvault
    targets:
      - select:
          kind: PrivateEndpoint
        fieldPaths:
          - spec.privateLinkServiceConnections.[...].privateLinkServiceReference.name

  # DnsZoneGroup needs PrivateEndpoint's name (after namePrefix)
  - source:
      kind: PrivateEndpoint
      name: keyvault-pe
      fieldPath: metadata.name
    targets:
      - select:
          kind: PrivateDnsZoneGroup
        fieldPaths:
          - spec.owner.name
```

## Final Structure

```
components/azure/keyvault-wiring/
└── kustomization.yaml          # ConfigMap → field replacements (5 rules)

instances/keyvault-1/
└── kustomization.yaml
    ├── resources: overlay
    ├── components: keyvault-wiring
    ├── configMapGenerator: instance-config
    └── replacements:           # Cross-resource refs only (2 rules)
        ├── Vault.name → PrivateEndpoint.privateLinkServiceReference.name
        └── PrivateEndpoint.name → PrivateDnsZoneGroup.owner.name
```

## Why This Can't Be Simplified Further

| Approach | Why It Fails |
|----------|--------------|
| All replacements in base | ConfigMap doesn't exist at base level |
| All replacements in overlay | Same problem - ConfigMap is at instance level |
| External replacements file | Kustomize security blocks external paths |
| All replacements in component | Cross-resource refs fail after namePrefix |

The 2 cross-resource replacements **must** remain at the instance level. This is a fundamental Kustomize limitation with no workaround.

## What Changes Require Updates

| Change | Where to Update |
|--------|-----------------|
| Add new ConfigMap field | Component (`keyvault-wiring`) |
| Add new resource to bundle | Base (`keyvault.yaml`) + Component (if needs wiring) |
| Change cross-resource wiring | All instance `kustomization.yaml` files |
| Change instance values | Instance `configMapGenerator` only |

## Key Kustomize Behaviors

1. **Replacements run after components merge** but source selectors match pre-transform names
2. **`namePrefix` applies after replacements** but replacement values capture post-transform state
3. **Security restrictions** block external file references for `patches:` and `replacements:` paths
4. **Components can be external** - they're loaded as modules, not file paths
