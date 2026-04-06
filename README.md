# DPU Intent Compiler

A vendor-neutral orchestration framework that translates high-level infrastructure policy intents into DPU-specific hardware configurations across Intel IPU, NVIDIA BlueField, AMD Pensando, and Broadcom Thor.

---

## Problem Statement

When migrating infrastructure functions from leaf switches to DPU NICs, each vendor (Intel, NVIDIA, AMD, Broadcom) exposes different SDKs, APIs, and capabilities. This creates:
- **Vendor lock-in** at the configuration layer
- **Duplicate orchestration logic** per vendor
- **No unified view** of what can be offloaded and where
- **Complex phased rollout** with no common abstraction

The Intent Compiler solves this by providing a single orchestration layer that maps vendor-neutral intents to vendor-specific DPU configurations.

---

## Architecture

```
+-----------------------------------------------------+
|                    dpuctl CLI                        |
|          (intent apply / status / discover)          |
+-------------------------+---------------------------+
                          |
+-------------------------v---------------------------+
|               Intent Compiler Core                   |
|                                                      |
|   Intent Parser --> Feature Mapper --> Plan Builder  |
|                                                      |
|   Decomposes high-level policy into atomic offload   |
|   operations, maps to vendor capabilities, builds    |
|   an execution plan respecting phase constraints     |
+-------------------------+---------------------------+
                          |
+-------------------------v---------------------------+
|           Vendor-Neutral API Layer                   |
|                                                      |
|   Networking    Security     Storage    Telemetry    |
|   (OVS, ACL,   (IPsec,     (NVMe-oF,  (sFlow,      |
|    NAT, tunnel) firewall)   virtio)    counters)     |
+-------------------------+---------------------------+
                          |
+-------------------------v---------------------------+
|              Vendor Bridge Layer                      |
|                                                      |
|  Intel IPDK  | NVIDIA DOCA | AMD PenSDK | Broadcom  |
|  Bridge      | Bridge      | Bridge     | TruFlow   |
+-------------------------+---------------------------+
                          |
+-------------------------v---------------------------+
|                  DPU Hardware                         |
|  Mount Evans | BlueField-3 | Naples/Elba | Thor     |
+------------------------------------------------------+
```

---

## Project Structure

```
intent_compiler/
|-- cmd/
|   +-- dpuctl/                  # CLI entry point
|       +-- main.go              # Main binary
|
|-- pkg/
|   |-- model/                   # Core domain models
|   |   |-- vendor.go            # Vendor enum, DPU device model
|   |   |-- feature.go           # Feature catalog & capability matrix
|   |   |-- intent.go            # Intent types (policy, offload requests)
|   |   +-- phase.go             # Migration phase definitions
|   |
|   |-- intent/                  # Intent compilation engine
|   |   |-- parser.go            # Parse high-level intents
|   |   |-- mapper.go            # Map intents to features per vendor
|   |   |-- planner.go           # Build execution plan with ordering
|   |   +-- compiler.go          # Top-level compiler orchestrator
|   |
|   |-- bridge/                  # Vendor bridge interface
|   |   |-- bridge.go            # Bridge interface definition
|   |   +-- registry.go          # Bridge plugin registry
|   |
|   |-- drivers/                 # Vendor-specific bridge implementations
|   |   |-- intel/
|   |   |   +-- bridge.go        # Intel IPDK bridge (P4, QAT, NVMe-oF)
|   |   |-- nvidia/
|   |   |   +-- bridge.go        # NVIDIA DOCA bridge (ASAP2, SNAP, RXP)
|   |   |-- amd/
|   |   |   +-- bridge.go        # AMD Pensando bridge (P4 pipeline)
|   |   +-- broadcom/
|   |       +-- bridge.go        # Broadcom TruFlow bridge (DASH/SONiC)
|   |
|   |-- phase/                   # Migration phase management
|   |   +-- manager.go           # Phase gating, readiness checks
|   |
|   +-- api/                     # gRPC/REST API server
|       +-- server.go            # API server for external orchestrators
|
|-- internal/
|   |-- config/
|   |   +-- config.go            # Configuration loading
|   +-- logger/
|       +-- logger.go            # Structured logging
|
|-- test/
|   +-- integration_test.go      # End-to-end integration tests
|
|-- dpu_vendor_analysis.md       # Vendor research & feature matrix
|-- go.mod                       # Go module definition
+-- go.sum
```

---

## Core Concepts

### 1. Intents

Intents are high-level policy declarations that describe *what* you want, not *how*:

```yaml
# Example: Encrypt all east-west traffic for tenant A
kind: SecurityIntent
spec:
  tenant: tenant-a
  action: encrypt
  scope: east-west
  method: ipsec
  cipher: aes-gcm-256

# Example: Offload OVS for all VMs on host-42
kind: NetworkingIntent
spec:
  host: host-42
  action: offload-vswitch
  features:
    - ovs-datapath
    - connection-tracking
    - nat
    - vxlan-tunnel
```

### 2. Feature Catalog

The feature catalog is the heart of the system -- a structured matrix of every offloadable feature, which vendors support it, how they implement it, and which migration phase it belongs to:

| Feature ID | Category | Phase | Intel | NVIDIA | AMD | Broadcom |
|------------|----------|-------|-------|--------|-----|----------|
| `net.ovs-offload` | Networking | 2 | IPDK/P4 | ASAP2 | P4 | TruFlow |
| `net.conntrack` | Networking | 2 | P4 | eSwitch | P4 | TruFlow |
| `net.nat` | Networking | 2 | P4 | eSwitch | P4 | TruFlow |
| `net.vxlan` | Networking | 2 | HW | HW | HW | HW |
| `sec.ipsec` | Security | 1 | Crypto eng | Crypto eng | Crypto eng | Crypto eng |
| `sec.firewall` | Security | 2 | P4+CT | eSwitch+CT | P4+CT | TruFlow+CT |
| `sec.macsec` | Security | 1 | No | BF3 only | Naples | Yes |
| `stor.nvmeof` | Storage | 3 | HW engine | SNAP | SW/ARM | HW-assisted |
| `stor.virtio-blk` | Storage | 3 | HW | SNAP | HW | HW |
| `stor.compression` | Storage | 3 | QAT | BF3 eng | HW eng | HW eng |
| `tel.sflow` | Telemetry | 1 | Yes | Yes | Yes | Yes |
| `tel.flow-counters` | Telemetry | 1 | Yes | Yes | Yes | Yes |
| `virt.sriov` | Virtualization | 3 | Yes | Yes | Yes | Yes |

### 3. Migration Phases

Functions are gated into 4 phases based on risk and dependency:

| Phase | Name | Risk | Key Functions |
|-------|------|------|---------------|
| **1** | Observability & Stateless Security | LOW | Telemetry, IPsec, MACsec, ACLs, checksum/TSO |
| **2** | Overlay Networking | MEDIUM | OVS offload, conntrack, NAT, tunnels, QoS, micro-seg |
| **3** | Storage & Virtualization | MEDIUM-HIGH | NVMe-oF, virtio, compression, SR-IOV, live migration |
| **4** | Full Disaggregation | HIGH | L4 LB, DPI, custom protocols, GPUDirect, service chaining |

Phase N+1 cannot begin until Phase N is validated in production.

### 4. Vendor Bridges

Each vendor bridge implements a common interface but translates to vendor-specific APIs:

```go
type Bridge interface {
    // Discovery
    Discover() (*DeviceInfo, error)
    Capabilities() []FeatureID

    // Networking
    ConfigureOVSOffload(cfg OVSConfig) error
    ConfigureTunnel(cfg TunnelConfig) error
    ConfigureACL(rules []ACLRule) error
    ConfigureNAT(cfg NATConfig) error

    // Security
    ConfigureIPsec(cfg IPsecConfig) error
    ConfigureFirewall(rules []FirewallRule) error

    // Storage
    ConfigureNVMeoF(cfg NVMeoFConfig) error
    ConfigureVirtioBlk(cfg VirtioBlkConfig) error

    // Telemetry
    ConfigureTelemetry(cfg TelemetryConfig) error

    // Lifecycle
    Status() (*DeviceStatus, error)
    Reset() error
}
```

### 5. Leaf Switch vs DPU Classification

The compiler enforces the function split:

**Moves to DPU** (11 functions):
1. OVS/vSwitch datapath
2. Connection tracking / stateful firewall
3. NAT (tenant-side)
4. VXLAN/Geneve/GRE tunnel termination
5. Micro-segmentation / per-VM ACLs
6. IPsec / MACsec encryption
7. NVMe-oF / storage virtualization
8. virtio emulation / SR-IOV
9. Per-VM QoS / rate limiting
10. Per-flow telemetry
11. Inline compression

**Stays on Leaf Switch** (9 functions):
1. Underlay routing (BGP/OSPF/IS-IS)
2. ECMP / fabric load balancing
3. Spanning Tree / L2 control
4. Inter-rack traffic engineering
5. ARP/ND suppression
6. DHCP relay
7. Physical port management
8. Infrastructure ACLs
9. Fabric-level sFlow/IPFIX

---

## CLI Usage

```bash
# Discover DPU hardware on a host
dpuctl discover --host host-42

# Show capabilities of a specific DPU
dpuctl capabilities --device bf3-host42 --vendor nvidia

# Apply an intent
dpuctl intent apply -f intent.yaml

# Show what the compiler would do (dry-run)
dpuctl intent plan -f intent.yaml --dry-run

# Check migration phase readiness
dpuctl phase status
dpuctl phase promote --to 2

# Show feature matrix
dpuctl features --vendor all --phase 1

# Check offload status
dpuctl status --host host-42
```

---

## Vendor-Specific Implementation Notes

### Intel IPU (IPDK Bridge)
- Uses P4 programs compiled via `p4c` targeting Mount Evans pipeline
- NVMe-oF uses dedicated fixed-function engine (no ARM CPU usage)
- QAT provides compression + crypto in a single pass
- Management via `infrap4d` gRPC daemon on ARM cores
- P4 programs portable between Tofino switches and IPU

### NVIDIA BlueField (DOCA Bridge)
- Uses DOCA SDK APIs: DOCA Flow, DOCA IPsec, DOCA DPI
- OVS offload via ASAP2 (TC-flower -> eSwitch hardware rules)
- Storage via SNAP (presents NVMe/virtio to host transparently)
- GPUDirect RDMA/Storage for AI/ML workloads (unique)
- RXP regex engine for line-rate DPI/IDS (unique)
- 16 ARM cores can run full container workloads

### AMD Pensando (PenSDK Bridge)
- Entire datapath is P4-programmable ASIC pipeline
- Memory-mapped flow tables support millions of concurrent flows
- Centrally managed via PSM (Policy and Services Manager)
- Best for distributed middlebox replacement (L4 LB, service chaining)
- Strongest P4 story but most closed SDK ecosystem

### Broadcom Thor (TruFlow Bridge)
- TruFlow engine programmed via TC-flower / direct API
- Native DASH/SONiC integration -- unified switch + DPU control plane
- Vertical integration: Tomahawk leaf + Thor DPU on same SONiC stack
- MACsec support across all generations
- `bnxt` kernel driver is upstream Linux

---

## Build & Run

```bash
# Initialize module and build
go mod init github.com/ravi/intent-compiler
go mod tidy
go build -o dpuctl ./cmd/dpuctl/

# Run tests
go test ./...

# Run with sample intent
./dpuctl intent plan -f examples/encrypt-tenant.yaml --dry-run
```

---

## Configuration

```yaml
# config.yaml
log_level: info
phase:
  current: 1
  auto_promote: false

devices:
  - id: bf3-host42
    vendor: nvidia
    model: bluefield-3
    host: host-42
    address: 192.168.1.42:50051
  - id: ipu-host43
    vendor: intel
    model: ipu-e2100
    host: host-43
    address: 192.168.1.43:50051

bridges:
  nvidia:
    sdk_path: /opt/mellanox/doca
    bfb_image: /images/bf3-latest.bfb
  intel:
    ipdk_path: /opt/ipdk
    p4_program: /p4/ovs_offload.p4
  amd:
    psm_endpoint: https://psm.internal:443
  broadcom:
    sonic_endpoint: https://sonic.internal:8080
```

---

## Testing Strategy

| Phase | Test Type | Description |
|-------|-----------|-------------|
| All | Unit tests | Model, parser, mapper, planner logic |
| All | Bridge mocks | Vendor bridges with mock backends |
| 1 | Integration | IPsec offload + telemetry on real DPU |
| 2 | Integration | OVS offload + conntrack + live migration |
| 3 | Integration | NVMe-oF + compression + failure injection |
| 4 | Integration | L4 LB + DPI + service chaining |

---

## Key Design Decisions

1. **Go** -- chosen for strong concurrency (gRPC servers, parallel device management), single binary deployment, and alignment with cloud-native tooling (SONiC, OPI are Go-heavy ecosystems)
2. **Plugin architecture for bridges** -- each vendor is a separate package implementing the same interface; new vendors added without touching core code
3. **Phase gating** -- the compiler refuses to apply intents for features above the current phase, preventing premature rollout
4. **Dry-run by default** -- `intent plan` shows exactly what would be configured before any hardware changes
5. **OPI-aligned API** -- the vendor-neutral layer mirrors OPI gRPC protobuf schemas for future interop
# intent_compiler
