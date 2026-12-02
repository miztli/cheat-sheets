# Common Questions

### Project estimation

1. How do you ideally express project estimations?

```text
Ideally, express estimates in “percent confident” attached to a single-point number. 

- We’re 90% confident in the 24-week schedule
- Best case 18 weeks vs 24 weeks worst case

Explicit probability is a good sign of a good estimate.
```

2. What actions can be done if we notice we're ahead / delayed from our target date?

```text
Once we commit to deliver at a particular date, then we control the project to meet the target:
- Refine scope - Remove / Redefine non-critical requirements
- Replace less experienced staff with more experienced staff
- Add / Remove staff to / from the project
- Re negotiate commitment date as last resource
```

### System Design Interview

1. Ask clarifying questions to solidify requirements. Understand the real problem(s).
   - Functional
   - Non functional
2. Handle the data: Understand data and its characteristics in order to look for appropriate data storage systems and data processing components for the System Design
3. Scope the problem to ensure you can solve it within the 35–40 minute time frame. 
4. Communicate constantly. Engage the interviewer to validate your thought process; do not design in silence.
   - Discuss components
   - Discuss trade-offs

### Non-functional requirements
- Availability: Availability measures system uptime and accessibility.
  - Techniques: Load Balancing, Replication, Rate Limiting, Caching, CDNs
- Maintainability: The system’s ability to be easily operated, understood, and modified.
- Reliability: The probability that a service will perform its intended functions for a specified period, It's quantified by using key metrics like MTBF (Mean Time Between Failures) and MTTR (Mean Time To Repair)
- Fault tolerance: Systems must function even when components fail by implementing fallback mechanisms.
- Performance: Measures a system’s ability to respond to requests and process data efficiently.
  - Techniques: Replication, Caching, CDNs, Better algorithm and data structure selection, use of low-level protocols
- Scalability: The ability to handle growing numbers of users while maintaining performance.
   - Techniques: 
     - Vertical (hardware upgrades)
     - Horizontal scaling (adding machines) - Auto scaling
     - Sharding: Splits a database into smaller shards to distribute data load across servers. Common techniques include key-range and hash-based sharding.
     - Modular design: EG. microservices.

### DB-related questions
- [ACID in RDBMS](../system-design/db-design.md)
- [Eventual consistency](../system-design/db-design.md)
- [Relational vs Non-relational DB](../system-design/db-design.md)
