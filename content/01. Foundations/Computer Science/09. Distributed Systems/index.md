---
title: Distributed Systems
---

Bab ini membahas bagaimana banyak komputer bekerja sama walaupun komunikasi tidak selalu cepat, node dapat gagal secara terpisah, dan data tersebar di beberapa tempat.

## Target Belajar

- Menjelaskan bagaimana beberapa server bekerja sama melalui jaringan.
- Membedakan latensi, network partition, dan partial failure.
- Menjelaskan cara sistem menghadapi kegagalan node.
- Membandingkan replication, sharding, dan model consistency.
- Menalar pilihan desain saat sistem tumbuh atau sebagian komponennya gagal.

## Materi

- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Fundamentals|Distributed Systems Fundamentals]] — karakteristik, client–server, peer-to-peer, dan scaling.
- [[01. Foundations/Computer Science/09. Distributed Systems/Communication|Communication]] — IPC, RPC, REST, queue, broker, dan komunikasi asynchronous.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Systems Challenges|Distributed Systems Challenges]] — latency, partisi jaringan, partial failure, fault tolerance, clock, dan pengurutan kejadian.
- [[01. Foundations/Computer Science/09. Distributed Systems/Data Distribution|Data Distribution]] — replication, partitioning, sharding, consistency, CAP, dan quorum.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Coordination|Distributed Coordination]] — leader election, consensus, Raft, Paxos, dan distributed locks.
- [[01. Foundations/Computer Science/09. Distributed Systems/Reliability and Scalability|Reliability & Scalability]] — load balancing, cache, failover, retry, idempotency, circuit breaker, dan service discovery.
- [[01. Foundations/Computer Science/09. Distributed Systems/Distributed Transactions|Distributed Transactions]] — 2PC, saga, dan penyelesaian transaksi yang terlihat bertahap.

## Bekal Dasar

- [[01. Foundations/Computer Science/02. Networking/Networking Fundamentals|Networking Fundamentals]] — link, latency, dan packet loss.
- [[01. Foundations/Computer Science/08. Database Systems/Database Types and Technologies|Database Types & Technologies]] — model database, replication, dan recovery.
