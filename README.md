# Home Server Monitoring Dashboard

A lightweight internal monitoring dashboard for Ubuntu home servers using Python, Flask, Supervisor, and systemd.

This project provides a simple LAN-only web dashboard to monitor expected services running on a home server or homelab environment.

---

# Features

* Monitor expected services from YAML inventory
* Check:

  * systemd services
  * supervisor services
* Lightweight Flask dashboard
* Auto-refresh monitoring UI
* Dark mode interface
* LAN-only monitoring
* Supervisor integration
* Extendable architecture

---

# Screenshot

```text id="4vjlwm"
Home Server Monitoring

Total Services: 4
Healthy: 4
Failed: 0
```

---

# Architecture

```text id="jlwm1a"
Monitoring Dashboard
   ↓
Flask Application
   ↓
Service Checker
   ↓
systemd + supervisor
```

---

# Project Structure

```text id="jlwm2b"
~/monitoring/
├── expected_services.yml
├── service_check.py
├── dashboard.py
├── templates/
│   └── index.html
```

---

# Requirements

* Ubuntu Server
* Python 3
* Flask
* PyYAML
* Supervisor

---

# Python Virtual Environment

Example virtual environment:

```text id="jlwm3c"
/home/USER/apps/venv
```

Activate:

```bash id="jlwm4d"
source /home/USER/apps/venv/bin/activate
```

Install dependencies:

```bash id="jlwm5e"
pip install flask pyyaml
```

---

# Service Inventory

Create:

```bash id="jlwm6f"
nano expected_services.yml
```

Example:

```yaml id="jlwm7g"
systemd:
  - cloudflared

supervisor:
  - screener-dashboard
  - telegram-bot
  - telegram-bot-web
```

---

# Service Checker

Run manually:

```bash id="’wini8h"
python service_check.py
```

Example output:

```text id="’wini9i"
=== Service Health Check ===
[OK] cloudflared -> active
[OK] preclosing-dashboard -> RUNNING
[OK] telegram-bot -> RUNNING
[OK] telegram-web -> RUNNING
```

---

# Flask Dashboard

Run dashboard:

```bash id="’wini0j"
python dashboard.py
```

Example listening address:

```text id="’wini1k"
http://0.0.0.0:5050
```

LAN access example:

```text id="’wini2l"
http://192.168.1.50:5050
```

---

# Auto Refresh Dashboard

Add inside `<head>` section:

```html id="’wini3m"
<meta http-equiv="refresh" content="60">
```

Dashboard refreshes automatically every 60 seconds.

---

# Supervisor Integration

Create:

```bash id="’wini4n"
sudo nano /etc/supervisor/conf.d/monitor-dashboard.conf
```

Example:

```ini id="’wini5o"
[program:monitor-dashboard]
directory=/home/USER/monitoring
command=/home/USER/apps/venv/bin/python dashboard.py

autostart=true
autorestart=true
startsecs=5

stderr_logfile=/var/log/monitor-dashboard.err.log
stdout_logfile=/var/log/monitor-dashboard.out.log

user=USER
environment=PYTHONUNBUFFERED=1
```

Reload supervisor:

```bash id="’wini6p"
sudo supervisorctl reread
sudo supervisorctl update
```

Start dashboard:

```bash id="’wini7q"
sudo supervisorctl start monitor-dashboard
```

Verify:

```bash id="’wini8r"
sudo supervisorctl status
```

---

# Security Notes

Recommended:

* Keep monitoring dashboard LAN-only
* Do not expose monitoring dashboard publicly
* Restrict access using firewall if needed

Example:

```bash id="’wini9s"
sudo ufw allow from 192.168.1.0/24 to any port 5050
```

---

# Future Improvements

Potential upgrades:

* Telegram alerts
* CPU/RAM monitoring
* Disk monitoring
* Docker monitoring
* SSL expiry checks
* Historical metrics
* Multi-server support
* Realtime websocket updates

---

# License

MIT License
