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
│                    COMPONENTS                                │
│  components/azure/keyvault-wiring/                          │
│  - ConfigMap → field replacements (shared across instances) │
└─────────────────────────┬───────────────────────────────────┘
                          │ included by
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                      OVERLAYS                                │
│  overlays/dev/keyvault/                                     │
│  - Environment defaults (SKU, retention, tags)              │
│  - nameReference config (cross-resource wiring)             │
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
│   │   ├── kustomization.yaml
│   │   └── storage-account.yaml    # SA + PE + DnsZoneGroup + DiagnosticSetting
│   └── managed-identity/
│
├── components/azure/               # Shared wiring logic
│   ├── keyvault-wiring/
│   │   └── kustomization.yaml      # ConfigMap → field replacements
│   └── storage-account-wiring/
│       └── kustomization.yaml
│
├── overlays/                       # Environment-specific defaults
│   ├── dev/
│   │   ├── keyvault/
│   │   │   ├── kustomization.yaml  # References base + applies dev-defaults
│   │   │   ├── dev-defaults.yaml   # standard SKU, 30-day retention
│   │   │   └── name-reference.yaml # Cross-resource reference wiring
│   │   └── storage-account/
│   │       ├── kustomization.yaml
│   │       ├── dev-defaults.yaml   # Standard_LRS
│   │       └── name-reference.yaml
│   └── prod/
│       ├── keyvault/
│       │   ├── kustomization.yaml
│       │   ├── prod-defaults.yaml  # premium SKU, 90-day retention
│       │   └── name-reference.yaml
│       └── storage-account/
│           ├── kustomization.yaml
│           ├── prod-defaults.yaml  # Standard_GRS
│           └── name-reference.yaml
│
└── environments/                   # Per-cluster configurations
    ├── dev/
    │   ├── 01/
    │   │   ├── kustomization.yaml  # Cluster entry point (Flux targets this)
    │   │   └── instances/
    │   │       ├── keyvault-1/
    │   │       │   └── kustomization.yaml
    │   │       ├── keyvault-2/
    │   │       └── storage-1/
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
namePrefix: dev01-kv3-

labels:
  - pairs:
      cluster: dev-01
      instance: keyvault-3
    includeSelectors: false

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

### 3. Register in cluster kustomization

Edit `environments/dev/01/kustomization.yaml`:
```yaml
resources:
  - ./instances/keyvault-1
  - ./instances/keyvault-2
  - ./instances/keyvault-3  # Add new instance
```

### 4. Validate

```bash
kustomize build environments/dev/01
```

## Quick Start: Add a New Storage Account Instance

### 1. Copy an existing instance

```bash
cp -r environments/dev/01/instances/storage-1 environments/dev/01/instances/storage-2
```

### 2. Edit `kustomization.yaml`

Update these fields:
```yaml
namePrefix: dev01-st2-

labels:
  - pairs:
      cluster: dev-01
      instance: storage-2
    includeSelectors: false

configMapGenerator:
  - name: instance-config
    literals:
      - azureName=stdev01app2                    # REQUIRED: Unique Azure SA name (3-24 chars, lowercase+numbers only)
      - resourceGroup=your-resource-group
      - subnetId=/subscriptions/.../subnets/private-endpoints
      - blobPrivateDnsZoneId=/subscriptions/.../privatelink.blob.core.windows.net
      - logAnalyticsWorkspaceId=/subscriptions/.../workspaces/your-workspace
```

**Note**: Storage account names must be 3-24 characters, lowercase letters and numbers only, globally unique.

### 3. Register in cluster kustomization

Edit `environments/dev/01/kustomization.yaml`:
```yaml
resources:
  - ./instances/storage-1
  - ./instances/storage-2  # Add new instance
```

## Instance Structure

### KeyVault Instance

Each KeyVault instance `kustomization.yaml` is minimal:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../../../../overlays/dev/keyvault      # Environment overlay

components:
  - ../../../../../components/azure/keyvault-wiring  # Shared replacements

namePrefix: dev01-kv1-
namespace: dev

labels:
  - pairs:
      cluster: dev-01
      instance: keyvault-1
    includeSelectors: false

configMapGenerator:
  - name: instance-config
    literals:
      - azureName=kv-dev01-app1
      - resourceGroup=dev-resources
      - tenantId=your-tenant-id
      - subnetId=/subscriptions/.../subnets/private-endpoints
      - privateDnsZoneId=/subscriptions/.../privatelink.vaultcore.azure.net
```

Cross-resource references (PE -> Vault, DnsZoneGroup -> PE) are handled automatically by the `nameReference` transformer in the overlay.

### Storage Account Instance

Each Storage Account instance `kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../../../../overlays/dev/storage-account

components:
  - ../../../../../components/azure/storage-account-wiring

namePrefix: dev01-st1-
namespace: dev

labels:
  - pairs:
      cluster: dev-01
      instance: storage-1
    includeSelectors: false

configMapGenerator:
  - name: instance-config
    literals:
      - azureName=stdev01app1
      - resourceGroup=dev-resources
      - subnetId=/subscriptions/.../subnets/private-endpoints
      - blobPrivateDnsZoneId=/subscriptions/.../privatelink.blob.core.windows.net
      - logAnalyticsWorkspaceId=/subscriptions/.../workspaces/dev-law
```

Cross-resource references (PE -> SA, DnsZoneGroup -> PE, DiagnosticSetting -> SA) are handled automatically by the `nameReference` transformer.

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

Each base contains a complete deployable unit:

**KeyVault** (`bases/azure/keyvault/`):
- Vault
- PrivateEndpoint
- PrivateDnsZoneGroup

**Storage Account** (`bases/azure/storage-account/`):
- StorageAccount
- PrivateEndpoint (blob)
- PrivateDnsZoneGroup
- DiagnosticSetting

This approach is simpler than splitting resources when they are **always deployed together**.

### How Cross-Resource References Work

ASO resources often need to reference each other (PE references Vault, DnsZoneGroup references PE). When `namePrefix` is applied, these references must be updated.

**Solution**: The `nameReference` transformer in each overlay automatically updates cross-resource references when `namePrefix` is applied.

```yaml
# overlays/dev/keyvault/name-reference.yaml
nameReference:
  - kind: Vault
    group: keyvault.azure.com
    fieldSpecs:
      - kind: PrivateEndpoint
        group: network.azure.com
        path: spec/privateLinkServiceConnections/privateLinkServiceReference/name

  - kind: PrivateEndpoint
    group: network.azure.com
    fieldSpecs:
      - kind: PrivateDnsZoneGroup
        group: network.azure.com
        path: spec/owner/name
```

**Requirement**: The reference value in the base must match the source resource's name exactly (e.g., `spec.owner.name: keyvault-pe` references the PrivateEndpoint named `keyvault-pe`).

### Why Use a Component for Wiring?

The `keyvault-wiring` component contains replacements that wire ConfigMap values to resource fields. This avoids duplicating replacement rules in every instance.

See [WIRING-SETUP.md](./WIRING-SETUP.md) for details.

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

### Deprecated Features

- `commonLabels` is deprecated -> Use `labels` with `includeSelectors: false`

## Extending to New Resource Types

1. Create base: `bases/azure/new-resource/` (include all related resources)
2. Create wiring component: `components/azure/new-resource-wiring/`
3. Create overlays with `name-reference.yaml`: `overlays/dev/new-resource/`, `overlays/prod/new-resource/`
4. Create instances: `environments/dev/01/instances/new-resource-1/`

Follow the same patterns as KeyVault.

## Additional Documentation

- [WIRING-SETUP.md](./WIRING-SETUP.md) - Detailed explanation of why the wiring structure exists
- [COMPONENTS.md](./COMPONENTS.md) - Reference guide for Kustomize Components
