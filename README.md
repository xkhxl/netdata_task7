# Monitor System Resources Using Netdata

## Objective

Install Netdata and visualize system and app performance metrics.

---

## Execution Steps

1. Run Netdata using Docker

  ```bash
  docker run -d --name=netdata -p 19999:19999 netdata/netdata
  ```

2. Access the Netdata Dashboard: `http://localhost:19999`

3. Key Metrics:

   a. System Overview – overall CPU, RAM, and disk snapshot

   b. CPU Utilization – live CPU usage percentage

   c. Memory Usage – used, cached, and free memory

   d. Disk I/O – read/write performance metrics

   e. Network Traffic – upload/download throughput

   f. Alerts Panel

4. Logs

```bash
docker logs netdata --tail 10
```
---

## Screenshots

**Docker Container Run**  
  ![Docker-Run](./screenshots/docker-run.png)

**Netdata System Overview**  
  ![Sys Overview](./screenshots/system-overview.png)

**Dashboard**  
  ![Dashboard](./screenshots/dashboard.png)

**Alerts**  
  ![Alerts](./screenshots/alerts.png)

**Logs**  
  ![Logs](./screenshots/logs.png)