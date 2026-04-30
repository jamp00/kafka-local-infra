# Kafka Local Infrastructure

Simple local Kafka environment using Docker Compose.

Includes:

- Apache Kafka (KRaft mode)
- Kafka UI

---

**Run Kafka**

```bash
docker compose up -d
```

---

**Stop Kafka**

```bash
docker compose down
```

---

**Reset Kafka (remove volumes/data)**

```bash
docker compose down -v
```

Use this when topics/internal offsets get corrupted during local tests.

---

**Kafka UI**

```text
http://localhost:8085
```

---

**Kafka Broker**

```text
localhost:9092
```

---

**Current stack**

- apache/kafka:3.7.1
- provectuslabs/kafka-ui:v0.7.2

---

**Notes**

This setup uses a single broker.

These configs are required so consumer groups work correctly in local development:

- KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1
- KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1
- KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1

---

**Purpose**

This repository is only intended to provide reusable local Kafka infrastructure for development/testing projects.

