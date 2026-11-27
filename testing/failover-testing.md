# Failover Testing

## Objective

Validate that Redundancy Group 1 can move from Node 0 to Node 1 and return to Node 0, while checking:

- Cluster role transitions.
- RETH interface availability.
- Virtual MAC address relearning by the Layer 2 switches.
- Upstream and downstream reachability.
- Observable packet interruption during transitions.

## Lab dependencies

| Item | Value |
|---|---|
| Cluster | vSRX two-node cluster, Cluster ID 1 |
| Junos | 23.2R2.21 |
| Redundancy group under test | RG1 |
| Node 0 priority | 200 |
| Node 1 priority | 100 |
| RG1 preempt | Enabled |
| RETH0 | 10.10.10.1/24 |
| RETH1 | 20.20.20.1/24 |
| Upstream test host | 10.10.10.2/24 |
| Downstream test host | 20.20.20.2/24 |

Both reth0 and reth1 belong to RG1. Therefore, both RETH interfaces move together when RG1 changes its active node.

## Test 1 – Baseline state

1. Run show chassis cluster status.
2. Confirm Node 0 is Primary for RG1 and Node 1 is Secondary.
3. Run show chassis cluster interfaces.
4. Confirm the control link, fabric links, reth0, and reth1 are Up.

Observed baseline: RG0 and RG1 were Primary on Node 0. The final interface output showed em0 Up, fab0/fab1 Up, and both reth0/reth1 Up.

## Test 2 – Baseline connectivity

From the upstream host:

~~~text
ping 10.10.10.1
~~~

From the downstream host:

~~~text
ping 20.20.20.1
~~~

Both hosts received five replies in the captured baseline test.

## Test 3 – Baseline MAC learning

Run show mac address-table on both Layer 2 switches.

Before failover, the captured tables showed:

| Switch | RETH MAC | Learned port |
|---|---|---|
| Upstream L2 switch | 0010.dbff.1000 | Et0/0 |
| Downstream L2 switch | 0010.dbff.1001 | Et0/0 |

The two host MAC addresses were learned on Et0/3.

## Test 4 – Manual failover to Node 1

On the cluster:

~~~text
request chassis cluster failover redundancy-group 1 node 1
~~~

Verify with:

~~~text
show chassis cluster status
~~~

Observed result: Node 1 became Primary for RG1 and Node 0 became Secondary. RG0 remained Primary on Node 0.

## Test 5 – MAC address movement

Run show mac address-table again on each switch.

Observed results:

| Switch | RETH MAC | Before | After |
|---|---|---|---|
| Upstream L2 switch | 0010.dbff.1000 | Et0/0 | Et0/1 |
| Downstream L2 switch | 0010.dbff.1001 | Et0/0 | Et0/1 |

The RETH virtual MAC addresses remained unchanged. The switches dynamically learned those MAC addresses on the Node 1-facing port, Et0/1. The host MAC addresses remained on Et0/3.

## Test 6 – Reachability after failover

SRX-originated tests after the RG1 failover:

- 10.10.10.2: 3 packets transmitted, 3 received, 0% loss.
- 20.20.20.2: 3 packets transmitted, 3 received, 0% loss.

The first upstream probe had a noticeably higher response time (601.615 ms); the following two replies were 2.778 ms and 2.215 ms. The downstream replies were 8.149 ms, 3.392 ms, and 3.369 ms.

## Test 7 – Failover reset

Reset the manual failover:

~~~text
request chassis cluster failover reset redundancy-group 1
~~~

Verify again with show chassis cluster status.

Observed result: Node 0 returned to Primary for RG1 and Node 1 returned to Secondary. The later captured status showed RG1 failover count 7.

## Test 8 – Continuous traffic during failover and reset

Two continuous host pings were run with a 1000 ms interval:

- Upstream-Host-PC to 10.10.10.1.
- DownStream-Host-PC to 20.20.20.1.

Observed results:

| Stream | Probes | Replies | Timeouts | Observed packet loss |
|---|---:|---:|---:|---:|
| Upstream | 46 | 44 | 2 | 4.35% |
| Downstream | 33 | 31 | 2 | 6.06% |

Timeouts were observed at:
- Upstream sequence 29 during manual failover and sequence 40 during reset.
- Downstream sequence 18 during manual failover and sequence 29 during reset.

Replies resumed after each timeout.

## Conclusion

The lab verified successful RG1 role changes, RETH MAC relearning on the new active-node-facing switch ports, and recovery of both upstream and downstream traffic.

The continuous ping tests observed one lost ICMP probe per transition in each stream. This demonstrates brief observed packet interruption followed by recovery; it does not demonstrate zero packet loss or provide an exact failover-convergence duration.
