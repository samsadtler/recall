---
recall: header
---

# PlanetScale

A cloud based database which runs on AWS and Google Cloud. Reasons for planet scale over other could based DB solutions

- On fast on device storage (CPU and Storage are colocated)
    - AWS and other services are connected through network CPU <-> Storage
    - CPU can fail at anytime (handled by redundancy) 

- Cost is almost always cheaper than other solutions
- offers sharding (horizontal and vertical)
- Handles need for availability with clones
- P99 latency is very consistent vs other platforms