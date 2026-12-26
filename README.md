# Awesome-High-Availability-Database-Clustering

# Top High-Availability Database Clustering Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Shared-Nothing & Shared-Storage Active-Active Clusters, Raft/Paxos Consensus Quorum, Synchronous Multi-Master Clustering, Automated Failover & Kubernetes Database Operators*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / enterprise database clustering suites** and **open-source projects** for **High-Availability Database Clustering**. These systems pool multiple database nodes into unified, fault-tolerant clusters—using active-active multi-master consensus, Raft/Paxos state-machine replication, cache-fusion/shared-storage architectures, automated leader election, and transparent connection routing to deliver 99.999% availability and zero-RPO resilience across node, availability-zone, and regional failures.

**Examples** include Oracle Real Application Clusters (RAC), CockroachDB Cloud, YugabyteDB Aeon, Google Cloud Spanner, Amazon Aurora, TiDB Cloud, Galera Cluster (MariaDB/Percona Enterprise), Azure Cosmos DB for PostgreSQL (Citus), SingleStore, and MongoDB Atlas (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for active-active distributed SQL & NewSQL clusters (`YugabyteDB`, `CockroachDB`, `TiDB`, `OceanBase`), synchronous multi-master & sharded MySQL/PostgreSQL clusters (`Galera Cluster`, `Percona XtraDB Cluster`, `Vitess`, `Citus`, `Apache ShardingSphere`), automated PostgreSQL HA clustering & Kubernetes operators (`Patroni`, `CloudNativePG`, `Pgpool-II`, `Zalando Postgres Operator`), and masterless NoSQL/edge clusters (`ScyllaDB`, `Apache Cassandra`, `rqlite`, `Dqlite`) — ideal for DBAs, SREs, database architects, and infrastructure engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Real Application Clusters (Oracle RAC & Exadata Cloud)](https://oracle.com)**  
  Enterprise active-active shared-disk database clustering architecture utilizing Cache Fusion over high-speed interconnects so multiple instances simultaneously access a single database with transparent failover.

- **[CockroachDB Cloud](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database automatically clustering nodes across availability zones and regions with Raft consensus, serializable ACID transactions, and zero-RPO survivability.

- **[YugabyteDB Aeon](https://yugabyte.com)**  
  Managed distributed PostgreSQL-compatible database delivering active-active multi-node tablet clustering, synchronous multi-AZ failover, and geo-partitioned cluster topologies.

- **[Google Cloud Spanner](https://google.com)**  
  Globally distributed, strongly consistent relational database cluster powered by TrueTime atomic clocks and Paxos consensus delivering external consistency and 99.999% availability.

- **[Amazon Aurora (Aurora PostgreSQL, MySQL & Limitless)](https://amazon.com)**  
  Cloud-native clustered relational database separating compute instances from a 6-way quorum distributed storage volume with multi-master read/write scaling and sub-30-second failover.

- **[TiDB Cloud](https://pingcap.com)**  
  Serverless and dedicated cloud HTAP database clustering stateless MySQL-compatible SQL nodes (`TiDB`) with Raft-replicated storage nodes (`TiKV`) and real-time columnar analytics (`TiFlash`).

- **[Galera Cluster Enterprise (MariaDB Enterprise Cluster / Percona)](https://galeracluster.com)**  
  True synchronous multi-master clustering solution for MariaDB and MySQL allowing read and write transactions on any cluster node simultaneously with automated node provisioning.

- **[Azure Cosmos DB for PostgreSQL (Managed Citus)](https://microsoft.com)**  
  Fully managed clustered PostgreSQL service powered by Citus distributing tables across coordinator and worker nodes for horizontal scale and high availability.

- **[SingleStore (SingleStore Helios)](https://singlestore.com)**  
  Distributed shared-nothing HTAP database clustering aggregator and leaf nodes to execute sub-millisecond operational transactions and real-time analytical SQL concurrently.

- **[MongoDB Atlas (Replica Sets & Sharded Clusters)](https://mongodb.com)**  
  Managed multi-cloud document database clustering self-healing replica sets and sharded routers (`mongos`) with automated primary election and global multi-region write zones.

## Open-Source GitHub Projects

- **[YugabyteDB (`yugabyte/yugabyte-db`)](https://github.com)**  
  Apache-2.0 open-source distributed PostgreSQL-compatible database clustering nodes via Raft consensus per tablet for active-active multi-AZ/multi-region OLTP with zero data loss.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  
  BSL-1.1 / open-source cloud-native distributed SQL database written in Go automatically balancing 64 MB Raft-replicated ranges across symmetric active-active cluster nodes.

- **[TiDB (`pingcap/tidb`) & TiKV (`tikv/tikv`)](https://github.com)**  
  Apache-2.0 CNCF graduated distributed NewSQL cluster uniting stateless MySQL-protocol SQL nodes (TiDB) with a Raft-replicated distributed key-value storage cluster (TiKV).

- **[Galera Cluster (`codership/galera`) & Percona XtraDB Cluster (`percona/percona-xtradb-cluster`)](https://github.com)**  
  GPL-2.0 synchronous multi-master clustering engine for MariaDB and MySQL using certification-based replication so every node acts as a writable primary with zero replication lag.

- **[Patroni (`patroni/patroni`)](https://github.com)**  
  MIT-licensed industry-standard PostgreSQL High Availability clustering template using Python and distributed consensus stores (etcd, Consul, ZooKeeper, Kubernetes) for automated leader election.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  
  CNCF sandbox Apache-2.0 Kubernetes operator managing declarative PostgreSQL clusters with synchronous quorum replication, automated self-healing failover, and rolling updates.

- **[Vitess (`vitessio/vitess`)](https://github.com)**  
  CNCF graduated Apache-2.0 MySQL clustering and horizontal sharding system (powering PlanetScale, Slack, and YouTube) with VTGate stateless query routers and VTOrc automated failover.

- **[Citus (`citusdata/citus`)](https://github.com)**  
  AGPL-3.0 PostgreSQL extension clustering coordinator and worker nodes into a distributed relational database with parallel query execution and high-availability replica failover.

- **[OceanBase (`oceanbase/oceanbase`)](https://github.com)**  
  Apache-2.0 enterprise-grade distributed relational database cluster written in C++ with Paxos consensus, multi-tenant resource isolation, and MySQL/Oracle compatibility.

- **[Apache ShardingSphere (`apache/shardingsphere`)](https://github.com)**  
  Apache-2.0 distributed database clustering middleware transforming standalone MySQL, PostgreSQL, and SQL Server instances into horizontally scaled, read-write split clusters.

- **[Pgpool-II (`pgpool/pgpool2`)](https://github.com)**  
  BSD-style clustering middleware for PostgreSQL providing built-in watchdog quorum, connection pooling, parallel query load balancing across read replicas, and automated failover.

- **[MySQL InnoDB Cluster (`mysql/mysql-server`)](https://github.com)**  
  GPL-2.0 native high-availability clustering solution built into MySQL Community Server combining Paxos-based Group Replication, MySQL Shell AdminAPI, and MySQL Router.

- **[ScyllaDB (`scylladb/scylladb`) & Apache Cassandra (`apache/cassandra`)](https://github.com)**  
  AGPL-3.0 / Apache-2.0 masterless, ring-based distributed wide-column clusters with zero single point of failure, consistent hashing, and tunable quorum consistency across data centers.

- **[Zalando Postgres Operator (`zalando/postgres-operator`)](https://github.com)**  
  MIT-licensed battle-tested Kubernetes operator deploying and scaling multi-node Patroni-backed PostgreSQL clusters with automated failover, connection pooling, and S3 backups.

- **[rqlite (`rqlite/rqlite`) & Dqlite (`canonical/dqlite`)](https://github.com)**  
  MIT / LGPL-3.0 lightweight, Raft-replicated distributed SQLite clusters delivering fault-tolerant synchronous clustering for edge infrastructure and control-plane metadata.

- **[ClickHouse (`ClickHouse/ClickHouse`) & StarRocks (`StarRocks/starrocks`)](https://github.com)**  
  Apache-2.0 distributed MPP columnar OLAP clusters coordinated via ClickHouse Keeper / Raft for high-availability, multi-replica real-time analytical querying.

- **[Apache Ignite (`apache/ignite-3`)](https://github.com)**  
  Apache-2.0 distributed memory-centric database and compute cluster providing Raft-replicated partitions, distributed ACID SQL transactions, and automatic rebalancing.

### Additional Strong Open-Source Options

- **[KubeBlocks (`apecloud/kubeblocks`)](https://github.com)** for an Apache-2.0 unified Kubernetes database control plane automating HA clusters across PostgreSQL, MySQL, MongoDB, Redis, and Kafka.
