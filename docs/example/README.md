# Deploy a 4-node test network

## Prerequisites

### Docker Desktop Resources

Increase Docker Desktop memory allocation:
- Set Memory to at least 8GB (12GB recommended)
- Set CPUs to at least 4

### Setup Cluster and Operator

From the `docs/example` directory:

```shell
# Create the kind cluster and install the operator via Helm (skipped when already running)
task cluster
```

Or run the operator locally from the project root: `task kind:reset`, then `task run` in another terminal.

## Workflow

From the `docs/example` directory:

```shell
# Install MetalLB and RustFS (object storage for stream uploaders)
task setup

# Deploy full 4-node network (orbit + all nodes + genesis), waits for pods ready
task deploy

# Or deploy node0 only + genesis (lightweight, e.g. for beacon testing)
task deploy:single

# Check status
task status

# Tail consensus node logs
task logs
```

## Block Node (optional)

```shell
# Set up kind + operator + RustFS, deploy the block node first, then the network with node0 streaming to it,
# then a mirror monitor (pinger) that sends transfers to node0 so blocks flow
task deploy:blocknode

# Check that the block node verifies node0's blocks and node0's keys survive a pod restart
task verify:blocknode

# Remove the pinger, the block node, its PVCs, and reset node0's block-nodes config
task destroy:blocknode
```

The block node is deployed before the consensus nodes so node0 starts with `block-nodes.json` and the stream properties already in place. Block signing needs a threshold of nodes streaming blocks (`BLOCKS`), so all four nodes get the block-node properties. Only node0 is connected to the block node (`FILE_AND_GRPC`); node1 to node3 write block files only (`FILE`). Config changes on a running consensus node need a pod restart, because the files are `subPath` mounts. `deploy:blocknode` runs `task deploy BLOCKNODE=true`, which also applies `helmcapsule/block-nodes-config.yaml` and `helmcapsule/applicationproperties.yaml` for every node.

Requires consensus node 0.80.0-alpha.4+ (the 0.79.x line has no published container image), block node 0.45.0+, and mirror node 0.166.0+ (the example uses 0.80.0-rc.8, 0.48.0, and 0.168.0); upgrade them together ([version compatibility](https://github.com/hiero-ledger/hiero-block-node/blob/main/docs/block-node/operations/version-compatibility.md)). Notes:

- Each `ConsensusCapsule` sets `persistentVolumeClaims.tss` (mounted at `data/tss`, `tss.tssKeysPath=data/tss`) so the node keeps its signing keys across restarts.
- `limits.memory` must cover heap + direct memory + ~3 GiB of native memory used at genesis (8Gi in the example).
- Every new genesis needs a fresh block node: `deploy:blocknode` deletes the block node and its PVCs before a new genesis, otherwise it rejects every block with `BAD_BLOCK_PROOF` ([resetting](https://github.com/hiero-ledger/hiero-block-node/blob/main/docs/block-node/operations/resetting-and-upgrading-the-block-node.md#resetting-tss-data-across-a-tss-library-change)).

## Proxy Sidecars (optional)

Each node has its own `EnvoyProxy`. To deploy proxies manually:

```shell
# EnvoyProxy — gRPC (50211) and gRPC-Web (8080) for browser/JS clients, routes directly to consensus node
kubectl apply -f node0/envoyproxycapsule.yaml
kubectl apply -f node1/envoyproxycapsule.yaml
kubectl apply -f node2/envoyproxycapsule.yaml
kubectl apply -f node3/envoyproxycapsule.yaml
```

The proxy derives its upstream from the CR name (e.g. `envoy-node1` → upstream `node1`). Override with `upstreamService` if needed.

## HAPI acceptance tests (yahcli ivy)

`task test:ivy` runs the yahcli `ivy scenarios` (crypto, file, consensus, xfers) twice: first against `node0` directly, then through `envoy-node0`. A failure that only shows up through the proxy points at Envoy, not the node.

```shell
task deploy:single      # or task deploy
task operator:upgrade   # existing cluster only
task test:ivy
```

- No published yahcli image matches consensus-node `0.80.0-rc.8`, so `yahcli:build` clones `hiero-consensus-node` at `v0.80.0-rc.8` into `/tmp` and builds `gcr.io/hedera-registry/yahcli:0.80.0-rc.8`. It needs JDK 25 (`JAVA_HOME`) and takes a while the first time; later runs reuse the image.
- Override with `CN_VERSION=...` when the node version changes, and `IVY_SCENARIOS="--crypto ..."` to pick scenarios.
- Each run is a Job in `solo-orbit` (`yahcli-ivy-direct`, `yahcli-ivy-proxy`); see `kubectl -n solo-orbit logs job/yahcli-ivy-proxy`.

## Cleanup

```shell
# Delete the kind cluster
task destroy

# Uninstall MetalLB and RustFS
task cleanup
```

## Data retention

- **PVCs outlive the capsule.** The operator does not set an owner reference on a `ConsensusCapsule`'s PVCs, so deleting the capsule (or its Orbit) never deletes consensus data.
- **Reinstall reuses them.** A capsule with the same namespace and node id picks up the existing PVCs.
- **Delete data on purpose.** Remove it with an explicit `kubectl delete pvc -n <namespace> -l <labels>`.
