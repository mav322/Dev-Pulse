# DevPulse

Lightweight, self-hosted server monitoring dashboard built with Python, Flask, and `psutil`. Tracks CPU, memory, disk, network I/O, system uptime, and top processes in the browser, refreshing every 2 seconds.

## Features

- **CPU** — total usage percentage, per-core bars, and frequency
- **Memory** — used/free RAM with live sparkline
- **Disk** — root filesystem usage breakdown
- **Network** — cumulative bytes sent/received with delta sparkline
- **Top Processes** — top 5 processes sorted by CPU usage
- **System Info** — hostname, OS, uptime, Python version
- **Threshold Alerts** — warning at 70% and critical at 90%
- **Health Endpoint** — `GET /health` for uptime checks

## Stack

- **Backend:** Python 3.8+, Flask, `psutil`
- **Frontend:** HTML, CSS, vanilla JavaScript, HTML5 Canvas
- **API:** JSON over HTTP

## Run Locally

```bash
git clone https://github.com/mav322/Dev-Pulse.git
cd Dev-Pulse

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

### Expose on Local Network (LAN)

By default, DevPulse binds to `127.0.0.1` with debug mode off. To access it from other devices on your local network:

```bash
FLASK_HOST=0.0.0.0 FLASK_PORT=5000 python app.py
```

> Do not set `FLASK_DEBUG=true` when binding to `0.0.0.0` — Flask's interactive debugger should never be exposed on a network. For long-running deployments, run it behind a WSGI server (such as `gunicorn`) and manage it with `systemd`.

## Run with Docker

```bash
docker build -t devpulse .
docker run -d --name devpulse -p 5000:5000 --restart unless-stopped devpulse
```

## API Endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/` | `GET` | Monitoring dashboard UI |
| `/api/stats` | `GET` | JSON snapshot of CPU, RAM, disk, network, system info, and top 5 processes |
| `/health` | `GET` | Returns `{ "status": "ok", "time": "..." }` |

## Project Structure

```text
Dev-Pulse/
├── app.py              # Flask server and API endpoints
├── requirements.txt    # Python dependencies
├── Dockerfile          # Container image definition
├── .dockerignore
├── .gitignore
├── templates/
│   └── index.html      # Dashboard UI
└── README.md
```

## Planned Improvements

- Historical metrics logging to SQLite
- Basic authentication for non-LAN access
- Alert notifications via webhook/email

## Author

**Mayank Virwani** — BCA Student, Manipal University Jaipur  
[GitHub](https://github.com/mav322) · [LinkedIn](https://linkedin.com/in/mayank-virwani-11133a212)

## License

MIT