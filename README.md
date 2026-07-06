# NetScanPro
A Python-based Network Port Scanner &amp; Service Enumerator with Flask web dashboard. Features TCP/UDP scanning, banner grabbing, OS fingerprinting, and SQLite-backed scan history with CSV export.
# 🔍 Network Port Scanner & Service Enumerator

A Python-based network security tool that scans a target host for open TCP/UDP ports, grabs service banners, performs OS fingerprinting, and displays results on a hacker-styled Flask web dashboard.

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Flask](https://img.shields.io/badge/Flask-3.1-black)
![License](https://img.shields.io/badge/License-Educational-green)

## ✨ Features

- 🔌 **TCP Port Scanning** — Detects open ports using socket connections
- 📡 **Banner Grabbing** — Retrieves service name/version from open ports
- 💻 **OS Fingerprinting** — Detects target OS using TTL analysis from ICMP ping
- 🗄️ **SQLite Storage** — Persists scan history in a local database
- 🌐 **Flask Web Dashboard** — Hacker-style UI with real-time scan progress (Matrix rain theme)
- 📊 **CSV Export** — Download scan results as a structured report

## 🛠️ Tech Stack

- **Backend:** Python, Flask, Socket, Scapy
- **Database:** SQLite3
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap

## 🚀 Installation

```bash
git clone https://github.com/your-username/network-port-scanner.git
cd network-port-scanner
pip install flask scapy
python app.py
```

Then open `http://127.0.0.1:5000` in your browser.

**Windows users:** Install [Npcap](https://npcap.com/#download) for Scapy support.

## 📸 Screenshots

*(Add your dashboard screenshots here)*

## ⚠️ Disclaimer

This tool is intended **strictly for educational purposes and authorized network auditing**. Do not scan networks or systems you do not own or have explicit permission to test. Unauthorized port scanning may violate laws and terms of service.

## 👥 Contributors

- Kamaldeep Kaur
- Sushil Kumar Swain

## 📄 License

This project is created for academic purposes as part of MCA coursework at Lovely Professional University.
