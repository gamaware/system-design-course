# ADR-004: Module Progression and Semester Mapping

## Status

Accepted

## Context

The 18-week semester includes 18 technical topics plus evaluation weeks. Topics build on
each other progressively: foundational concepts (compute, networking) precede advanced
topics (distributed messaging, serverless, containers). The repository structure must
reflect this pedagogical progression.

## Decision

The folder numbers follow the topic progression. Canvas delivers the topics in its own module
order, listed below, and some folders share a Canvas module:

| Folder | Topic | Canvas module |
| ------ | ----- | ------------- |
| 01 | Introduction and horizontal scalability (ECS demo) | Módulo 1 |
| 02 | Compute fundamentals (EC2 basics) | Módulo 2 |
| 03 | Load balancing (HAProxy) | Módulo 3 |
| 04 | DNS (dig and BIND9) | Módulo 4 |
| 05 | Key characteristics of distributed systems | Módulo 5 |
| 06 | Security (HTTPS, TLS, OAuth 2.0, Keycloak) | Módulo 6 |
| 07 | Networking (TCP/IP, traffic capture) | Módulo 7 |
| 08 | Cloud networking (AWS VPC, IaC) | Módulo 7 |
| 09 | Distributed file systems | Módulo 8 |
| 10 | Databases (replication, consistency, indexing) | Módulo 9 |
| 11 | Caching and CDN | Módulo 10 |
| 12 | Proxies (forward, reverse) | Módulo 11 |
| 17 | Containers (Docker, Kubernetes with kind) | Módulo 12 |
| 18 | Game server hosting (Agones) | Módulo 12 |
| 14 | Distributed messaging (RabbitMQ) | Módulo 13 |
| 13 | Solutions architecture | Módulo 14 |
| 15 | Serverless (AWS Lambda) | Módulo 15 |
| 16 | Artificial intelligence | Módulo 16 |

Evaluation checkpoints:

- First exam after Canvas Módulo 6 (security).
- Second exam after Canvas Módulo 14 (solutions architecture). Módulo 15 and Módulo 16 come
  after it.
- Quizzes distributed throughout the semester.

Canvas numbers labs and activities in the order they are due, not by folder. The "Canvas
equivalence" table in the root README and the "In Canvas" note at the top of each folder README
give the Canvas number of each evaluation.

## Consequences

- Modules can be taught independently but are designed for sequential delivery.
- Labs in later modules may reference concepts from earlier ones.
- New topics take the next free folder number (see ADR-001), and adding one requires updating
  the README, PR template, and ADR-001.
- When Canvas reorders or renumbers, folders keep their names and only the root README table,
  the "In Canvas" notes and the table above change.
