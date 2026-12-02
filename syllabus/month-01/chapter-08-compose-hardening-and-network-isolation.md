# Month 1 — Chapter 8: Compose Hardening & Network Isolation

- **Parent Volume:** [Month 1 Handbook Index](../month-01.md)
- **Mandatory Deliverable:** [ADR-001: Container Runtime & Base Image Selection](../../docs/adr/001-container-runtime-and-base-image.md)

---

## 1. Learning Objectives

By the end of this chapter, you will be able to:

1. **Segment Multi-Tier Networks in Docker Compose:** Isolate backend datastores (`redis`, `postgres`) on `internal: true` bridge networks with zero host/internet routes.
2. **Enforce Complete Container Hardening:** Apply `read_only`, `cap_drop: [ALL]`, `no-new-privileges:true`, bounded `tmpfs`, resource limits, and `healthcheck` dependencies uniformly.

---

## 2. Core Concepts & Network Isolation Architecture

```mermaid
flowchart LR
  HOST["Host Loopback (127.0.0.1:8080 ONLY)"] -->|"edge_net"| API["orders-api (UID 65532, read_only)"]
  API -->|"backend_net (internal: true)"| REDIS["redis:7.4.1-alpine (UID 999, read_only)"]
  REDIS -.->|"NO Default Gateway / NO NAT"| INTERNET["Internet (Blocked)"]
```

- **Why `internal: true` Matters:** By default, Docker bridge networks attach a `MASQUERADE` NAT gateway allowing any compromised datastore container to open outbound reverse shells to the internet. Setting `internal: true` omits the default gateway completely—making outbound exfiltration from `redis` impossible at the routing table level.
- **Why `127.0.0.1:8080:8080` Matters:** Default `8080:8080` binds `0.0.0.0`, bypassing `ufw`/`iptables` host firewalls and exposing local dev services across public/office Wi-Fi.

---

## 3. Production-Grade Annotated Compose Stack

```yaml
services:
  orders-api:
    image: bootcamp/orders-api:1.0.0
    user: "65532:65532"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=16m
    ports:
      # NON-DEFAULT: Loopback bind prevents exposing dev services on public NICs.
      - "127.0.0.1:8080:8080"
    networks:
      - edge_net
      - backend_net
    depends_on:
      redis:
        condition: service_healthy
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 64M

  redis:
    image: redis:7.4.1-alpine
    user: "999:999"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    tmpfs:
      - /tmp:rw,noexec,nosuid,nodev,size=16m
    command: ["redis-server", "--save", "", "--appendonly", "no"]
    networks:
      - backend_net
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: "0.50"
          memory: 128M

networks:
  edge_net:
    driver: bridge
  backend_net:
    driver: bridge
    internal: true
```

---

## 4. Practical Exercise & References

- **Exercise:** Deploy the hardened Compose stack, use `nsenter --target <redis_pid> --net ip route` to verify zero default gateway on `backend_net`, and verify `trivy config compose.yaml --severity HIGH,CRITICAL --exit-code 1` exits `0`.
- **Official Reference:** Docker Compose Networking & Security Reference: <https://docs.docker.com/compose/how-tos/networking/>
