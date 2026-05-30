# Prometheus + Grafana Monitoring Setup

Two servers:
- **Monitor Server** — runs Prometheus + Grafana
- **App Server** — runs Node Exporter

---

## App Server — Install Node Exporter

**1. Download and install**
```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.1/node_exporter-1.8.1.linux-amd64.tar.gz
tar xvf node_exporter-1.8.1.linux-amd64.tar.gz
sudo mv node_exporter-1.8.1.linux-amd64/node_exporter /usr/local/bin/
```

**2. Create system user**
```bash
sudo useradd --no-create-home --shell /bin/false node_exporter
sudo chown node_exporter:node_exporter /usr/local/bin/node_exporter
```

**3. Create systemd service**
```bash
sudo tee /etc/systemd/system/node_exporter.service > /dev/null <<EOF
[Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
EOF
```

**4. Enable and start**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
```

**5. Allow port 9100 in firewall**
```bash
sudo ufw allow 9100/tcp
```

Verify: `curl http://localhost:9100/metrics`

---

## Monitor Server — Install Prometheus

**1. Download and install**
```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.52.0/prometheus-2.52.0.linux-amd64.tar.gz
tar xvf prometheus-2.52.0.linux-amd64.tar.gz
sudo mv prometheus-2.52.0.linux-amd64/{prometheus,promtool} /usr/local/bin/
sudo mkdir -p /etc/prometheus /var/lib/prometheus
sudo mv prometheus-2.52.0.linux-amd64/{consoles,console_libraries,prometheus.yml} /etc/prometheus/
```

**2. Create system user**
```bash
sudo useradd --no-create-home --shell /bin/false prometheus
sudo chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
sudo chown prometheus:prometheus /usr/local/bin/{prometheus,promtool}
```

**3. Configure scrape target**

Edit `/etc/prometheus/prometheus.yml` and add the app server under `scrape_configs`:
```yaml
scrape_configs:
  - job_name: "node_exporter"
    static_configs:
      - targets: ["<APP_SERVER_IP>:9100"]
```

**4. Create systemd service**
```bash
sudo tee /etc/systemd/system/prometheus.service > /dev/null <<EOF
[Unit]
Description=Prometheus
After=network.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus/ \
  --web.console.templates=/etc/prometheus/consoles \
  --web.console.libraries=/etc/prometheus/console_libraries

[Install]
WantedBy=multi-user.target
EOF
```

**5. Enable and start**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now prometheus
```

Verify: `curl http://localhost:9090`

---

## Monitor Server — Install Grafana

**1. Add repository and install**
```bash
sudo apt-get install -y apt-transport-https software-properties-common
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install -y grafana
```

**2. Enable and start**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now grafana-server
```

**3. Allow ports in firewall**
```bash
sudo ufw allow 9090/tcp   # Prometheus
sudo ufw allow 3000/tcp   # Grafana
```

---

## Connect Grafana to Prometheus

1. Open Grafana at `http://<MONITOR_SERVER_IP>:3000` (default login: `admin` / `admin`)
2. Go to **Connections > Data Sources > Add data source**
3. Select **Prometheus**
4. Set URL to `http://localhost:9090`
5. Click **Save & Test**

---

## Import a Node Exporter Dashboard

1. Go to **Dashboards > Import**
2. Enter dashboard ID `1860` (Node Exporter Full)
3. Select your Prometheus data source
4. Click **Import**
