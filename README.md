# ⚔️ DDoS SENTINEL — Enterprise Edition

![FastAPI](https://img.shields.io/badge/FastAPI-0.136-blue.svg)
![WebSockets](https://img.shields.io/badge/WebSockets-Real--Time-green.svg)
![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**Real-Time Attack & Defense Simulation Platform**

---

## 🎯 Overview

DDoS SENTINEL is an enterprise-grade cybersecurity simulation platform that demonstrates real-time DDoS attack and defense capabilities. Built with professional architecture, it features two separate dashboards — one for launching attacks and one for defending against them.

---

## 🏠 Landing Page

Choose your side:
- 💥 **Attacker HQ** — Launch continuous DDoS attacks
- 🛡️ **Defender HQ** — Monitor traffic & block malicious IPs

---

## ⚡ Features

### 💥 Attacker Dashboard
- HTTP Flood, Slowloris, Multi-Page assault modes
- Adjustable thread intensity (10-500)
- Continuous attack until blocked
- Real-time attack statistics
- Blocked overlay when IP banned
- Mission log with timestamps

### 🛡️ Defender Dashboard
- Live traffic monitoring
- Threat level detection (NORMAL → SUSPICIOUS → CRITICAL)
- Per-IP request tracking
- Manual BLOCK/UNBLOCK controls
- Real-time alert feed
- Connected IPs with threat indicators

### 📡 Real-Time Updates
- WebSocket-powered (no polling)
- Instant state synchronization
- Live RPS counters
- Automatic dashboard updates

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | FastAPI + uvicorn |
| Real-Time | WebSockets |
| Frontend | HTML5 + TailwindCSS + JavaScript |
| Styling | Premium dark theme, glassmorphism |
| Architecture | Modular backend services |

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/henokyoyo/ddos-sentinel.git
cd ddos-sentinel

# Install dependencies
pip install -r requirements.txt

# Start the server
python backend/app.py