# Juniper SRX Chassis Cluster LAB

A two-node Juniper vSRX chassis cluster lab built in PNETLab using Junos OS 23.2R2.21. The lab focuses on cluster formation, control and fabric connectivity, redundant Ethernet (reth) interfaces, redundancy groups, Layer 2 MAC learning, manual failover, and traffic recovery.

## Lab Overview

| Item | Value |
|---|---|
| Platform | Juniper vSRX |
| Junos version | 23.2R2.21 |
| Lab environment | PNETLab |
| Cluster ID | 1 |
| Nodes | 2 (Node 0 and Node 1) |
| Configured reth count | 2 |
| Redundancy groups | RG0 and RG1 |
| RETH interfaces | reth0 and reth1 |
| Upstream network | 10.10.10.0/24 |
| Downstream network | 20.20.20.0/24 |

The cluster uses `em0` for the control link, two fabric member interfaces, and two redundant Ethernet interfaces. Both `reth0` and `reth1` are assigned to Redundancy Group 1, so they move together during an RG1 failover.

## Topology

![Juniper SRX Chassis Cluster Topology](docs/images/SRX-Chassis-Cluster-Topology.svg)

The topology image retains the PNETLab interface labels. **Those labels are not the same as the interface names displayed by Junos after cluster activation.** Refer to the mapping section below before applying any interface configuration.

> The topology has been redrawn as native vector SVG artwork. Device positions, connections, and PNETLab interface labels follow the submitted topology; the graph-paper background was removed for legibility.

## Important: PNETLab vs. Junos Interface Mapping

Interface numbering changes between the PNETLab node labels and the interfaces shown inside Junos. This is especially important for the two inter-node links.

| PNETLab interface label | PNETLab NIC | Node 0 – Junos | Node 1 – Junos | Purpose |
|---|---:|---|---|---|
| `ge-0/0/0` | NIC 2 | `em0` | `em0` | Cluster control / heartbeat |
| `ge-0/0/1` | NIC 3 | `ge-0/0/0` | `ge-7/0/0` | Fabric link member |
| `ge-0/0/2` | NIC 4 | `ge-0/0/1` | `ge-7/0/1` | Upstream member of `reth0` |
| `ge-0/0/3` | NIC 5 | `ge-0/0/2` | `ge-7/0/2` | Downstream member of `reth1` |

### Control-link clarification

- PNETLab cable 1 is connected to PNETLab `ge-0/0/0` / NIC 2.
- Inside Junos, this connection is presented as `em0` on the cluster nodes.
- **Do not configure `em0` as a normal user interface.** Junos uses it automatically for cluster control/heartbeat communication in this lab.
- The control interface was verified as `em0 – Up`.

### Fabric-link clarification

- PNETLab cable 2 is connected to PNETLab `ge-0/0/1` / NIC 3.
- Inside Junos, it appears as `ge-0/0/0` on Node 0 and `ge-7/0/0` on Node 1.
- These Junos interfaces are assigned as members of the logical fabric interfaces `fab0` and `fab1`, respectively.

**Always use the Junos interface names in CLI configuration commands.** The labels printed beside the links in the topology image are PNETLab labels.

See [Interface Mapping](docs/configuration/interface-mapping.md) for the full mapping reference.

## Logical Interface and IP Addressing

| Logical interface | Junos physical members | Redundancy group | Cluster IP address | Connected segment |
|---|---|---:|---|---|
| `reth0.0` | Node 0 `ge-0/0/1` + Node 1 `ge-7/0/1` | 1 | `10.10.10.1/24` | Upstream |
| `reth1.0` | Node 0 `ge-0/0/2` + Node 1 `ge-7/0/2` | 1 | `20.20.20.1/24` | Downstream |

### Test hosts and switches

| Device | Interface / port | Address / MAC | Purpose |
|---|---|---|---|
| UpStream-Host-PC | `eth0` | `10.10.10.2/24` | Tests reachability to `reth0` |
| UpStream-L2-SW | `Et0/0` | Learns `0010.dbff.1000` before failover | Node 0-facing switch port |
| UpStream-L2-SW | `Et0/1` | Learns `0010.dbff.1000` after failover | Node 1-facing switch port |
| UpStream-L2-SW | `Et0/3` | Host MAC `0050.7966.6869` | Upstream host |
| DownStream-Host-PC | `eth0` | `20.20.20.2/24` | Tests reachability to `reth1` |
| DownStream-L2-SW | `Et0/0` | Learns `0010.dbff.1001` before failover | Node 0-facing switch port |
| DownStream-L2-SW | `Et0/1` | Learns `0010.dbff.1001` after failover | Node 1-facing switch port |
| DownStream-L2-SW | `Et0/3` | Host MAC `0050.7966.686a` | Downstream host |

The two host addresses are in separate /24 subnets. The upstream host is used to test `reth0`; the downstream host is used to test `reth1`.

## Cluster Design

| Redundancy group | Node 0 priority | Node 1 priority | Preempt | Role in this lab |
|---|---:|---:|---|---|
| RG0 | 200 | 100 | No | Cluster control / `lo0` redundancy group |
| RG1 | 200 | 100 | Yes | Owns `reth0` and `reth1` |

- Cluster ID: **1**
- `reth-count`: **2**
- RG1 preemption is enabled.
- RG0 preemption is not enabled in the captured configuration.
- Both redundant Ethernet interfaces belong to RG1. They are not configured as independent redundancy groups.

## Configuration

The recorded configuration commands are collected in [cluster-configuration.set](docs/configuration/cluster-configuration.set).

The configuration was built in stages:

1. Configure root authentication locally on each vSRX using the interactive password prompt.
2. Enable chassis clustering with Cluster ID 1 and the appropriate node ID on each vSRX, then reboot each node.
3. Configure node-specific hostname groups.
4. Map the Junos physical interfaces to the fabric interfaces.
5. Configure the reth count and redundancy-group priorities.
6. Assign the upstream physical interfaces to `reth0` and the downstream physical interfaces to `reth1`.
7. Assign both RETH interfaces to RG1 and configure their cluster IP addresses.
8. Commit the cluster configuration and verify the interfaces and cluster state.

### Activation commands

Run the following commands on the respective nodes from operational mode:

```text
# On Node 0
set chassis cluster cluster-id 1 node 0 reboot

# On Node 1
set chassis cluster cluster-id 1 node 1 reboot
```

The root password was entered interactively. No password or credential is stored in this repository.

### Configuration notes

- The hostname groups captured in the session are `node0 → vSRX-Node0` and `node1 → vSRX-Node1`.
- The exact host-inbound ping configuration command was truncated in the original console capture. It is intentionally not reconstructed or guessed in the configuration file.
- No switch configuration commands were included in the captured session. Switch behavior is documented from the observed MAC address tables instead.

## Verification and Test Results

The lab was verified through Junos operational commands, host-to-RETH pings, SRX-to-host pings, switch MAC address tables, manual failover, and continuous ICMP tests.

| Test | Observed result |
|---|---|
| Cluster formation | Node 0 and Node 1 joined Cluster ID 1 |
| Control link | `em0` Up |
| Fabric links | `fab0` and `fab1` Up; physical/monitored status Up/Up |
| RETH state | `reth0` Up and `reth1` Up |
| Upstream host reachability | `10.10.10.2 ↔ 10.10.10.1` successful |
| Downstream host reachability | `20.20.20.2 ↔ 20.20.20.1` successful |
| Virtual MAC learning | Both switches learned the RETH MAC dynamically |
| MAC movement | Both RETH MAC addresses moved from `Et0/0` to `Et0/1` after RG1 failover |
| Manual RG1 failover | Node 1 became Primary |
| Failover reset | Node 0 returned to Primary after reset |
| Traffic continuity | One ICMP probe timed out per observed transition on each host stream; traffic recovered |

### Connectivity test summary

- SRX CLI ping to `10.10.10.2`: 2/2 replies, 0% packet loss.
- SRX CLI ping to `20.20.20.2`: 2/2 replies, 0% packet loss.
- Upstream host ping to `10.10.10.1`: 5/5 replies in the initial host test.
- Downstream host ping to `20.20.20.1`: 5/5 replies in the initial host test.
- After manual failover, SRX CLI pings to both test hosts returned 3/3 replies.

### MAC movement summary

| Switch | RETH virtual MAC | Before failover | After failover |
|---|---|---|---|
| Upstream L2 switch | `0010.dbff.1000` (`reth0`) | `Et0/0` | `Et0/1` |
| Downstream L2 switch | `0010.dbff.1001` (`reth1`) | `Et0/0` | `Et0/1` |

The virtual MAC addresses remained unchanged; the switch learning port changed to the Node 1-facing port. The host MAC addresses remained learned on `Et0/3`.

### Continuous traffic during failover

| Host stream | Probes observed | Successful replies | Timeouts | Observed loss |
|---|---:|---:|---:|---:|
| Upstream → `10.10.10.1` | 46 | 44 | 2 | 4.35% |
| Downstream → `20.20.20.1` | 33 | 31 | 2 | 6.06% |

The timeout sequence numbers were:
- Upstream: sequence 29 during manual failover and sequence 40 during failover reset.
- Downstream: sequence 18 during manual failover and sequence 29 during failover reset.

These results show successful traffic recovery with brief observed packet interruption. They do **not** establish a precise outage duration; the test used one-second ICMP probes.

Detailed command outputs are available in:
- [Cluster setup and verification outputs](docs/outputs/cluster-verification.txt)
- [Connectivity and MAC learning outputs](docs/outputs/connectivity-and-mac-learning.txt)
- [Failover and traffic-continuity outputs](docs/outputs/failover-and-traffic-continuity.txt)
- [Failover test procedure and analysis](testing/failover-testing.md)

## Useful Verification Commands

Run these commands from Junos operational mode:

```text
show chassis cluster status
show chassis cluster interfaces
show chassis cluster information
show interfaces terse
```

Manual failover and reset used in the lab:

```text
request chassis cluster failover redundancy-group 1 node 1
request chassis cluster failover reset redundancy-group 1
```

## Repository Structure

```text
Juniper-SRX-Chassis-Cluster-LAB/
├── README.md
├── changelog.md
├── docs/
│   ├── configuration/
│   │   ├── cluster-configuration.set
│   │   └── interface-mapping.md
│   ├── images/
│   │   └── SRX-Chassis-Cluster-Topology.svg
│   └── outputs/
│       ├── cluster-verification.txt
│       ├── connectivity-and-mac-learning.txt
│       └── failover-and-traffic-continuity.txt
└── testing/
    └── failover-testing.md
```

## Scope and Limitations

- This is a lab validation of a two-node vSRX cluster, not a production deployment guide.
- Both RETH interfaces are in RG1, so the tests validate a shared RG1 transition.
- The continuous ping test observed one lost probe on each transition per host stream. No zero-loss claim is made.
- The test does not measure exact failover convergence time.
- The recorded host-inbound ping command is incomplete in the source console capture and has not been guessed.

## Lab Status and Future Integration

This repository documents an **experimental SRX chassis cluster lab** created to validate the basic clustering, redundancy, failover, and traffic-recovery behavior in a dedicated test environment.

The cluster documented here is a preliminary implementation. **The SRX chassis cluster will be deployed and integrated into the larger enterprise lab currently under development.** That future integration will allow the cluster to be tested as part of the broader network topology and its related services.

