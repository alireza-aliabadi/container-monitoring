# About
container monitoring service which have **cadvisor** to fetch container metrics, **prometheus** to fetch and transmit metrics to grafana, **grafana** to visualisation. includes ***cpu usage***, ***memory usage***, ***network usage*** reports.
### structure
![Project Structure](./structure.png)
# Usage

### Used Ports
-  8080 --> CAdvisor
-  9090 --> Prometheus
-  3000 --> Grafana

### CAdvisor
```docker compose -f cadvisor.compose.yml up -d```

### Prometheus&Grafana
```docker compose -f prometheus-grafana.compose.yml up -d```
> for setup specific service (prometheus/grafana) use:
```docker compose -f prometheus-grafana.compose.yml up -d <service name>```

> you can add your ***cadvisor*** instances in **prometheus.yml** config file in **config** directory.

> **[Docker-monitoring-template.json](./Docker-monitoring-template.json)** or **[Docker-monitoring-template.json](./Docker-monitoring-template-with-ips.json)** is preconfigured grafana dashboard which can import and use it as your wish.

#### Screenshots
![img1](./img1.jpg)

![img2](./img2.png)