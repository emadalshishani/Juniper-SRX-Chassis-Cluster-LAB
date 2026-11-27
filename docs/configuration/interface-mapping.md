# Interface Mapping: PNETLab vs. Junos

## Why this mapping matters

The interface names shown beside links in the PNETLab topology are not the same as the interface names presented inside Junos after chassis-cluster activation.

Use the PNETLab labels to identify the virtual NIC/cable in the topology editor. Use the Junos names in CLI configuration.

## Mapping table

| PNETLab interface label | PNETLab NIC | Node 0 – Junos interface | Node 1 – Junos interface | Cluster function |
|---|---:|---|---|---|
| ge-0/0/0 | NIC 2 | em0 | em0 | Control link / heartbeat |
| ge-0/0/1 | NIC 3 | ge-0/0/0 | ge-7/0/0 | Fabric member link |
| ge-0/0/2 | NIC 4 | ge-0/0/1 | ge-7/0/1 | Upstream RETH0 member |
| ge-0/0/3 | NIC 5 | ge-0/0/2 | ge-7/0/2 | Downstream RETH1 member |

## Cable 1 – Control link

- PNETLab cable interface: ge-0/0/0 / NIC 2.
- Junos interface: em0 on the cluster nodes.
- Junos uses em0 automatically for cluster control/heartbeat communication in this lab.
- Do not configure em0 as an ordinary data interface.
- Verification output showed the control interface em0 as Up.

## Cable 2 – Fabric link

- PNETLab cable interface: ge-0/0/1 / NIC 3.
- Node 0 Junos interface: ge-0/0/0.
- Node 1 Junos interface: ge-7/0/0.
- The recorded configuration assigns Node 0 ge-0/0/0 as fab0's member and Node 1 ge-7/0/0 as fab1's member.

Captured commands:

~~~text
set interfaces fab0 fabric-options member-interfaces ge-0/0/0
set interfaces fab1 fabric-options member-interfaces ge-7/0/0
~~~

## External data links

### Upstream – reth0

- PNETLab label: ge-0/0/2 / NIC 4.
- Node 0 Junos member: ge-0/0/1.
- Node 1 Junos member: ge-7/0/1.
- RETH IP: 10.10.10.1/24.
- Upstream test host: 10.10.10.2/24.
- Both physical members are assigned to reth0, and reth0 belongs to RG1.

### Downstream – reth1

- PNETLab label: ge-0/0/3 / NIC 5.
- Node 0 Junos member: ge-0/0/2.
- Node 1 Junos member: ge-7/0/2.
- RETH IP: 20.20.20.1/24.
- Downstream test host: 20.20.20.2/24.
- Both physical members are assigned to reth1, and reth1 belongs to RG1.

## Important reminder

The interface labels in the submitted PNETLab topology image remain as shown by PNETLab. They must not be copied directly into Junos configuration without applying the mapping table above.
