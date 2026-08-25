# Week 8 - Tuesday : Grafana Dashboards

## Task
- Run Grafana in Docker
- Connect it to the Prometheus instance from yesterday
- Build a simple dashboard panel showing the `up` metric

## Solution
```bash
docker run -d --name grafana -p 3000:3000 grafana/grafana
```
1. Open http://localhost:3000 (default login admin/admin)
2. Go to **Connections > Data sources > Add data source > Prometheus**
3. Set URL to `http://host.docker.internal:9090`
4. Create a new Dashboard > Add panel > Query: `up`

**Explanation:** Grafana visualizes metrics stored in Prometheus (or other data sources) as dashboards, making it easier to spot trends and anomalies than raw numbers.
