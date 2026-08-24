# Week 8 - Monday : Monitoring Concepts - Prometheus Basics

## Task
- Run Prometheus in Docker
- Configure it to scrape metrics from itself (default self-monitoring)

## Solution
`prometheus.yml`:
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

```bash
docker run -d --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus
```
Open http://localhost:9090 and run a query like `up`.

**Explanation:** Prometheus periodically "scrapes" (pulls) metrics from configured targets and stores them as time-series data, which you can query with PromQL.
