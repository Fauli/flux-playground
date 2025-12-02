# FluxCD Multi-Cluster Azure Resource Management

A GitOps repository for managing Azure resources (KeyVault, StorageAccount, ManagedIdentity) across multiple Kubernetes clusters using **FluxCD**, **Azure Service Operator v2**, and **pure Kustomize** (no Helm).

## Problem Statement

Managing Azure resources via ASO across multiple clusters leads to:
- Duplicated YAML manifests per cluster
- Inconsistent configuration drift
- High maintenance overhead when scaling

This repository solves these issues using a **layered Kustomize composition pattern**.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      INSTANCES                               │
│  environments/dev/01/instances/keyvault-1/                  │
│  - namePrefix, namespace, instance-specific config          │
└─────────────────────────┬───────────────────────────────────┘
                          │ references
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                      OVERLAYS                                │
│  overlays/dev/keyvault/                                     │
│  - Environment defaults (SKU, retention, tags)              │
│  - Single source of truth per env + resource type           │
└─────────────────────────┬───────────────────────────────────┘
                          │ references
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                       BASES                                  │
│  bases/azure/keyvault/                                      │
│  - Complete resource bundle (Vault + PE + DNS Zone Group)   │
│  - Shared across all environments                           │
└─────────────────────────────────────────────────────────────┘
```

## Directory Structure

```
flux-playground/
├── bases/azure/                    # Complete resource bundles
│   ├── keyvault/
│   │   ├── kustomization.yaml
│   │   └── keyvault.yaml           # Vault + PrivateEndpoint + PrivateDnsZoneGroup
│   ├── storage-account/
│   └── managed-identity/
│
├── overlays/                       # Environment-specific defaults
│   ├── dev/
│   │   └── keyvault/
│   │       ├── kustomization.yaml  # References base + applies dev-defaults
│   │       └── dev-defaults.yaml   # standard SKU, 30-day retention
│   └── prod/
│       └── keyvault/
│           ├── kustomization.yaml
│           └── prod-defaults.yaml  # premium SKU, 90-day retention, purge protection
│
└── environments/                   # Per-cluster configurations
    ├── dev/
    │   ├── 01/
    │   │   ├── kustomization.yaml  # Cluster entry point (Flux targets this)
    │   │   └── instances/
    │   │       ├── keyvault-1/
    │   │       │   ├── kustomization.yaml
    │   │       │   └── instance.yaml
    │   │       └── keyvault-2/
    │   └── 02/
    │       └── instances/keyvault-{1,2,3}/
    └── prod/
        └── 01/
            └── instances/keyvault-1/
```

## Quick Start: Add a New KeyVault Instance

### 1. Copy an existing instance

```bash
cp -r environments/dev/01/instances/keyvault-1 environments/dev/01/instances/keyvault-3
```

### 2. Edit `kustomization.yaml`

Update these fields:
```yaml
# Change namePrefix to be unique
namePrefix: dev01-kv3-

# Update labels
labels:
  - pairs:
      cluster: dev-01
      instance: keyvault-3

# Update configMapGenerator with your values
configMapGenerator:
  - name: instance-config
    literals:
      - azureName=kv-dev01-app3        # REQUIRED: Unique Azure resource name
      - resourceGroup=your-resource-group
      - tenantId=your-tenant-id
      - subnetId=/subscriptions/.../subnets/private-endpoints
      - privateDnsZoneId=/subscriptions/.../privatelink.vaultcore.azure.net
```

**Important**: The `azureName` field sets the actual name of the KeyVault in Azure. This must be globally unique across all Azure subscriptions. The `namePrefix` only affects the Kubernetes resource name.

### 3. Edit `instance.yaml` (optional)

Add instance-specific annotations or overrides.

### 4. Register in cluster kustomization

Edit `environments/dev/01/kustomization.yaml`:
```yaml
resources:
  - ./instances/keyvault-1
  - ./instances/keyvault-2
  - ./instances/keyvault-3  # Add new instance
```

### 5. Validate

```bash
kustomize build environments/dev/01
```

## Validation

```bash
# Validate a single instance
kustomize build environments/dev/01/instances/keyvault-1

# Validate an entire cluster
kustomize build environments/dev/01

# Validate all clusters
for dir in environments/*/*; do
  echo "=== $dir ==="
  kustomize build "$dir" > /dev/null && echo "OK" || echo "FAILED"
done
```

## Flux Integration

Create a Flux Kustomization per cluster:

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: azure-resources-dev-01
  namespace: flux-system
spec:
  interval: 10m
  sourceRef:
    kind: GitRepository
    name: flux-playground
  path: ./environments/dev/01
  prune: true
  wait: true
```

## Design Decisions & Caveats

### Why Bundle Resources in Base?

Each base contains a complete deployable unit. For KeyVault, this means:
- Vault
- PrivateEndpoint
- PrivateDnsZoneGroup

This approach is simpler than using Kustomize Components when resources are **always deployed together**. Components are better suited for truly optional features.

### Why Nested Overlays?

**Problem**: Kustomize v5+ has security restrictions that prevent patches from referencing files outside the kustomization's directory tree.

```
# This FAILS:
patches:
  - path: ../../../../../overlays/dev/patches/dev-defaults.yaml
# Error: security; file 'overlays/dev/...' is not in or below 'instances/keyvault-1'
```

**Solution**: Create per-resource-type overlays (`overlays/dev/keyvault/`) that combine base + env defaults. Instances reference these as **resources** (allowed), not patches.

```yaml
# This WORKS:
resources:
  - ../../../../../overlays/dev/keyvault  # External resources are allowed
```

### Why ConfigMap + Replacements?

Kustomize doesn't support variable substitution natively. The pattern:
1. `configMapGenerator` creates a ConfigMap with instance values
2. `replacements` injects these values into resource fields

### Azure Resource Naming vs Kubernetes Naming

ASO resources have two different names:
- **Kubernetes name** (`metadata.name`): The name in Kubernetes, affected by `namePrefix` (e.g., `dev01-kv1-keyvault`)
- **Azure name** (`spec.azureName`): The actual resource name in Azure (e.g., `kv-dev01-app1`)

```yaml
# In kustomization.yaml:
namePrefix: dev01-kv1-              # Affects Kubernetes metadata.name
configMapGenerator:
  - name: instance-config
    literals:
      - azureName=kv-dev01-app1     # Sets spec.azureName (actual Azure name)
```

If `spec.azureName` is not set, ASO defaults to using the Kubernetes name, which could cause conflicts when multiple instances exist.

### Cross-Resource References

When resources reference each other (e.g., PrivateDnsZoneGroup → PrivateEndpoint), use `replacements` to wire them after `namePrefix` is applied:

```yaml
replacements:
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

### Deprecated Features

- `commonLabels` is deprecated → Use `labels` with `includeSelectors: false`

## Extending to New Resource Types

1. Create base: `bases/azure/storage-account/` (include all related resources: SA + PE + DNS Zone Group)
2. Create overlays: `overlays/dev/storage-account/`, `overlays/prod/storage-account/`
3. Create instances: `environments/dev/01/instances/storage-app1/`

Follow the same patterns as KeyVault.
