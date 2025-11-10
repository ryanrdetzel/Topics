# CAP Theorem and PACELC

## Summary

Fundamental theorems describing trade-offs in distributed systems. CAP theorem states that distributed systems can guarantee only two of three properties: Consistency, Availability, and Partition tolerance. PACELC extends this by adding latency considerations: if there's a Partition, choose Availability or Consistency; Else, choose Latency or Consistency.

## Key Concepts

- **CAP Theorem**: Choose 2 of 3: Consistency, Availability, Partition tolerance
- **PACELC**: Partition (A/C) Else Latency/Consistency trade-off
- **CP Systems**: Prioritize consistency (e.g., ZooKeeper, etcd, HBase)
- **AP Systems**: Prioritize availability (e.g., Cassandra, DynamoDB, CouchDB)
- **Network partitions**: When parts of system cannot communicate
- **Split-brain**: When partitioned nodes operate independently
- **Eventual consistency**: Convergence after partition heals

## Keywords

CAP theorem, PACELC, consistency, availability, partition tolerance, network partition, split brain, Byzantine failures, consensus, distributed consensus, CP system, AP system, CA system, eventual consistency, strong consistency, linearizability, quorum, majority consensus, leader election, distributed systems theory, trade-offs, fault tolerance, network failures, system design choices, data consistency models