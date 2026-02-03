# Crusoe Topology Provider

The Crusoe topology provider enables SLURM topology-aware scheduling for Crusoe Cloud clusters. It works with the **Crusoe Slurm Operator** offering to automatically discover and configure network topology based on InfiniBand partitions.

## How It Works

The provider reads topology information from Kubernetes node labels that are automatically applied to Crusoe Cloud nodes:

| Label | Level | Description |
|-------|-------|-------------|
| `crusoe.ai/ib.partition.networkId` | L1 (Datacenter) | Network/Fabric identifier |
| `crusoe.ai/ib.partition.id` | L2 (Spine) | InfiniBand partition identifier |
| `crusoe.ai/pod.id` | L3 (Block) | Pod (leaf switch) identifier |

This creates a **3-tier topology** 

### Topology Structure

```
topology/tree (Ethernet Network - ALL nodes)
═══════════════════════════════════════════

root
├── network-1                              ← GPU nodes
│   ├── partition-ibp-1
│   │   ├── pod-1 → [gpu-1, gpu-2, gpu-3, gpu-4]
│   │   └── pod-2 → [gpu-5, gpu-6, gpu-7, gpu-8]
│   └── partition-ibp-2
│       ├── pod-3 → [gpu-9, gpu-10]
│       └── pod-4 → [gpu-11, gpu-12]
│
└── cpu-network                            ← CPU nodes
    └── cpu-partition
        └── cpu-pod → [cpu-1, cpu-2, cpu-3, cpu-4]
```

### CPU Node Handling

Nodes without IB labels (CPU-only nodes) are automatically placed in a fallback partition:
- `DatacenterID`: `cpu-network`
- `SpineID`: `cpu-partition`
- `BlockID`: `cpu-pod`

This ensures CPU nodes are visible to SLURM scheduling while being grouped separately from GPU nodes.

## Usage

When using the Crusoe Slurm Operator, topology discovery is configured automatically. No additional credentials or API keys are required because the provider reads network topology directly from Kubernetes node labels that are automatically managed by Crusoe CMK (Cloud Managed Kubernetes).

## Output Format

Example SLURM topology.conf output (with CPU nodes):

```
# network-8e9d509a=8e9d509a-4454-4d59-af02-3a49eba111f9
SwitchName=network-8e9d509a Switches=partition-msi-h200-icat-ibp
# network-cpu-netw=cpu-network
SwitchName=network-cpu-netw Switches=partition-cpu-part
# partition-msi-h200-icat-ibp=76034b3f-a826-4fb5-8a76-9afd8bc9fa8b
SwitchName=partition-msi-h200-icat-ibp Switches=pod-ca6b3558
# partition-cpu-part=cpu-partition
SwitchName=partition-cpu-part Switches=pod-cpu-pod
# pod-ca6b3558=ca6b3558-e3bf-fad1-2748-73582365f740
SwitchName=pod-ca6b3558 Nodes=test-cluster-h200-[0-1]
# pod-cpu-pod=cpu-pod
SwitchName=pod-cpu-pod Nodes=test-cluster-c1as-0
```

The hierarchy in this example:
- **L1 Network**: `network-8e9d509a` (GPU) and `network-cpu-netw` (CPU fallback)
- **L2 Partition**: `partition-msi-h200-icat-ibp` (uses human-readable name from label)
- **L3 Pod**: `pod-ca6b3558` (truncated UUID)
