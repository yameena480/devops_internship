# Week 8 - Wednesday : Centralized Logging (ELK/EFK Basics)

## Task
Understand and diagram the ELK stack (Elasticsearch, Logstash, Kibana) and how logs flow through it.

## Solution
**Flow:**
```
App logs -> Filebeat/Logstash (collect + parse) -> Elasticsearch (store + index) -> Kibana (search + visualize)
```

Minimal local test with Docker Compose:
```yaml
version: "3.9"
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.13.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
  kibana:
    image: docker.elastic.co/kibana/kibana:8.13.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
```

**Explanation:** Centralized logging aggregates logs from many services into one searchable place, essential once you have more than a couple of servers/containers to debug across.
