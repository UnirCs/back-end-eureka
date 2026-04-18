# back-end-eureka

**Eureka Server** for the **UNIR Supplies** microservices ecosystem. Acts as the **Service Discovery** registry, allowing all microservices to register themselves and discover each other without hardcoded URLs.

[Official Documentation](https://cloud.spring.io/spring-cloud-netflix/reference/html/) · [More information](https://www.baeldung.com/spring-cloud-netflix-eureka)

---

## How it works

The Eureka Server is annotated with `@EnableEurekaServer` and configured as a **standalone registry** (it does not register with itself nor fetch the registry from other peers). All client microservices (e.g., `supplies-catalogue`, `supplies-orders`) register here and use the registry to resolve service names to actual network locations.

```
┌─────────────────────┐
│    Eureka Server    │  ← This project (port 8761)
│  (Service Registry) │
└────────┬────────────┘
         │  registers / discovers
    ┌────┴─────┬──────────────┐
    ▼          ▼              ▼
catalogue   orders    ... other services
```

---

## Configuration

Key properties in `application.yml`:

| Property | Default | Description |
|----------|---------|-------------|
| `server.port` | `8761` | HTTP port for the Eureka dashboard and registry API. Configurable via `PORT` env var. |
| `eureka.client.registerWithEureka` | `false` | Prevents the server from registering itself as a client. |
| `eureka.client.fetchRegistry` | `false` | Prevents the server from fetching the registry (standalone mode). |
| `eureka.instance.hostname` | `localhost` | Hostname advertised to clients. Configurable via `EUREKA_HOST` env var. |
| `eureka.server.renewal-percent-threshold` | `0.90` | Threshold for Eureka self-preservation mode. If the percentage of renewed leases drops below this value, Eureka stops evicting instances. |

### Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `8761` | Server listening port |
| `EUREKA_HOST` | `localhost` | Eureka instance hostname (set to the public hostname in production) |

---

## Build & Run

### Compile and package

```bash
mvn clean package
```

### Run locally

```bash
java -jar target/eureka-0.0.1-SNAPSHOT.jar
```

The Eureka dashboard will be available at [http://localhost:8761](http://localhost:8761).

### Docker

The project includes a **multi-stage Dockerfile**:

1. **Build stage**: Uses `maven:3.9.12-eclipse-temurin-25` to compile and package the project.
2. **Runtime stage**: Uses `eclipse-temurin:25-jre` for a lightweight production image.

```bash
docker build -t eureka-server .
docker run -p 8761:8761 eureka-server
```

---

## Deploy on Railway

Deploy this Eureka server standalone:

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/template/HM8cFB?referralCode=jesus-unir)

Deploy the full Spring microservices ecosystem:

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/template/f6CKpT?referralCode=jesus-unir)

---
