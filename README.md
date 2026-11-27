# Namma Parking

A microservices-based smart car parking management application built with **Spring Boot**, **Spring Cloud**, and **Angular**, containerized with **Docker** and automated via **GitHub Actions**.

---

## Architecture Overview

Namma Parking follows a distributed microservices architecture with centralized configuration, service discovery, API gateway routing, and fault tolerance (Resilience4j).

```text
                    +---------------------+
                    |  namma-parking-ui   |
                    |     (Angular)       |
                    +----------+----------+
                               |
                               v
                    +----------+----------+
                    |     api-gateway     |
                    +----------+----------+
                               |
         +---------------------+---------------------+
         |                     |                     |
         v                     v                     v
+--------+--------+   +--------+--------+   +--------+--------+
|  auth-service   |   |  user-service   |   | parking-service |
+--------+--------+   +--------+--------+   +--------+--------+
         |                     |                     |
         +---------------------+---------------------+
                               |
              +----------------+----------------+
              |                                 |
              v                                 v
   +----------+----------+           +----------+----------+
   |    eureka-server    |           |    config-server    |
   +---------------------+           +----------+----------+
                                                |
                                                v
                                     +----------+----------+
                                     | microservices-config|
                                     |        -repo        |
                                     +---------------------+
