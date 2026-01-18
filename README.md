# 🏠 Home Monitoring Stack

> Simple home server monitoring setup using **Prometheus**, **Node Exporter**, **Grafana**, and **Alertmanager** with Telegram notifications.

[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![WSL2](https://img.shields.io/badge/WSL2-Compatible-FCC624?logo=linux&logoColor=black)](https://docs.microsoft.com/en-us/windows/wsl/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)

**Fully developed and tested on WSL2 (Ubuntu on Windows)** — run locally on Windows without dual-boot or full VM setup.

---

## ✨ Features

| Component | Description |
|-----------|-------------|
| **Prometheus** | Collects and stores host metrics |
| **Node Exporter** | Provides CPU, memory, disk, network metrics |
| **Grafana** | Visualizes data with [Node Exporter Full](https://grafana.com/grafana/dashboards/1860) dashboard |
| **Alertmanager** | Routes alerts to Telegram |
| **CPU Alert** | Triggers when CPU > 80% for 5+ minutes |

---

## 📋 Prerequisites

- ✅ Windows 10/11 with **WSL2** enabled
- ✅ **Docker Desktop** with WSL2 backend  
  `Settings → General → Use WSL 2 based engine`
- ✅ WSL integration enabled  
  `Settings → Resources → WSL Integration → ✓ your Ubuntu distro`
- ✅ Telegram bot token and chat ID ([setup instructions](#-telegram-bot-setup))

---

## 📁 Project Structure

```
home-monitoring-stack/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── rules/
│   ├── high-cpu.yml          # Main alert: CPU > 80%
│   └── test-alert.yml        # Optional always-firing test alert
├── alertmanager/
│   └── alertmanager.yml      # Telegram receiver configuration
└── README.md
```

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
# Open WSL terminal (Start → Ubuntu or `wsl` in PowerShell)
git clone <your-repo-url> home-monitoring-stack
cd home-monitoring-stack
```

### 2. Configure Telegram Notifications

<details>
<summary>📱 <strong>Telegram Bot Setup</strong></summary>

1. **Create a bot** via [@BotFather](https://t.me/BotFather):
   - Send `/newbot`
   - Follow prompts to name your bot
   - Copy the **bot token**

2. **Get your chat ID**:
   - Send any message to your new bot
   - Open in browser:
     ```
     https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
     ```
   - Find `"chat":{"id":...}` in the response
   - Personal chat = positive number
   - Group/channel = negative number (usually starts with `-100...`)

3. **Update configuration**:
   ```bash
   nano ./alertmanager/alertmanager.yml
   ```
   Replace `<YOUR_BOT_TOKEN>` and `<YOUR_CHAT_ID>` with your values.

</details>

### 3. Start the Stack

```bash
docker compose up -d
```

> ⏳ First run may take a few minutes to pull images.

### 4. Verify Services

| Service | URL | Notes |
|---------|-----|-------|
| **Prometheus** | [localhost:9090](http://localhost:9090) | Check `Status → Targets` — job "node" should be **UP** |
| **Grafana** | [localhost:3000](http://localhost:3000) | Login: `admin` / `admin` |
| **Alertmanager** | [localhost:9093](http://localhost:9093) | View active alerts |

### 5. Setup Grafana Dashboard

1. Go to [Grafana](http://localhost:3000) → **Dashboards** → **Import**
2. Enter dashboard ID: `1860`
3. Select datasource: **Prometheus**
4. Choose instance: `localhost` in variables
5. Click **Import** → Refresh

---

## 🧪 Testing Alerts

### Test Alert (Always Firing)

If `rules/test-alert.yml` is present, wait 1–2 minutes after startup.  
You should receive a test message in Telegram.

### Real CPU Alert

```bash
# Install stress tool
sudo apt update && sudo apt install stress -y

# Generate high CPU load for 10 minutes
stress --cpu $(nproc) --timeout 600
```

- ⏱️ Wait **5–6 minutes** (alert has `for: 5m` threshold)
- 📱 Receive **HighCPUUsage** alert in Telegram
- Press `Ctrl+C` to stop → receive **Resolved** notification

---

## 🔧 Useful Commands

```bash
# View logs
docker compose logs -f

# Restart all services
docker compose down && docker compose up -d

# Stop everything
docker compose down

# Check running containers
docker compose ps
```

---

## 🔗 Quick Links

| Service | URL |
|---------|-----|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Alertmanager | http://localhost:9093 |

---

## 🐛 Troubleshooting

<details>
<summary><strong>No metrics in Grafana?</strong></summary>

1. Check Prometheus Targets page: [localhost:9090/targets](http://localhost:9090/targets)
2. Ensure `node-exporter` is **UP**
3. Verify datasource is configured correctly in Grafana

</details>

<details>
<summary><strong>Connection refused?</strong></summary>

Ensure ports are exposed in `docker-compose.yml`:

```yaml
node-exporter:
  ports:
    - "9100:9100"
```

</details>

<details>
<summary><strong>Services not responding?</strong></summary>

```bash
# Restart the stack
docker compose down && docker compose up -d

# If needed, restart WSL (in Windows PowerShell)
wsl --shutdown
```

</details>

<details>
<summary><strong>Telegram alerts not working?</strong></summary>

1. Verify bot token is correct
2. Confirm chat ID (check for negative sign if group/channel)
3. Ensure you've sent at least one message to the bot
4. Check Alertmanager logs: `docker compose logs alertmanager`

</details>

---

## 💡 Why WSL2?

Native Windows Docker has significant issues with:
- Linux-specific mounts (`/proc`, `/sys`)
- Host networking for Node Exporter

**WSL2 provides a real Linux kernel inside Windows** — perfect for running this classic Prometheus stack without the overhead of a full virtual machine.

---

## 🗺️ Roadmap

### 🔔 Alerts & Notifications

- [ ] **New alert rules**
  - Memory usage > 85%
  - Disk space < 10% free
  - Network interface down
  - System load average high
  - Service/container restart detection
  
- [ ] **Enhanced Telegram formatting**
  - Rich HTML formatting with icons
  - Severity-based message styling (🔴 critical, 🟡 warning, 🟢 resolved)
  - Include graphs/sparklines via Grafana image rendering
  - Action buttons (acknowledge, silence)

- [ ] **Multi-channel notifications**
  - Discord webhook integration
  - Slack incoming webhooks
  - Email (SMTP) support
  - PagerDuty for on-call escalation

### 📊 Monitoring & Visualization

- [ ] **Docker container monitoring**
  - cAdvisor integration for container metrics
  - Per-container CPU/memory/network stats
  - Container restart alerts

- [ ] **Log aggregation**
  - Loki + Promtail stack
  - Centralized log search in Grafana
  - Log-based alerting

- [ ] **Custom Grafana dashboards**
  - Home overview dashboard
  - Alert history panel
  - Network traffic analysis

### 🔐 Security & Maintenance

- [ ] **SSL certificate monitoring**
  - Expiry alerts (30/14/7 days before)
  - Blackbox exporter for endpoint checks

- [ ] **Uptime monitoring**
  - HTTP endpoint health checks
  - Response time tracking
  - SLA reporting

- [ ] **Backup monitoring**
  - Backup job success/failure alerts
  - Backup age verification

### 🚀 Infrastructure

- [ ] **High availability setup**
  - Prometheus federation
  - Alertmanager clustering
  
- [ ] **Remote write support**
  - Long-term metrics storage (Thanos/Mimir)
  
- [ ] **Auto-discovery**
  - Dynamic target discovery
  - Service mesh integration

---

## 📄 License

MIT License — feel free to use and modify.

---

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Open issues for bugs or feature requests
- Submit pull requests with improvements
- Share your custom alert rules

---

<div align="center">

**Happy monitoring! 🚀**

Made with ❤️ for home server enthusiasts

</div>