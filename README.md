# Baby Watcher

An automatic baby-monitoring alert system that frees parents from continuously watching a video feed of their sleeping child.

## What it does

- **Watches** — An iPad in the baby's room captures video and streams it to a server
- **Detects** — The server runs motion and audio detection to classify the baby's state (sleeping, stirring, waking, urgent)
- **Alerts** — Sends tiered notifications to the parent's iPhone, loud enough to bypass silent mode
- **Streams** — On-demand live video so the parent can judge the situation before rushing in

## Architecture

```
Camera Sources              Server                    Clients
─────────────              ──────                    ───────
iPad (web app)  ──┐                                  
Arlo (RTSP)     ──┼──▶  Ingest  ──▶  Detector  ──▶  Notifier ──▶ iPhone (alerts)
RPi camera      ──┤        │                            │
Android phone   ──┘        ▼                            ▼
                      Stream relay  ◀─────────────  Live view (web)
```

Detection runs on the server, not on the camera device. Camera sources are plugins — adding a new one (Arlo, Android, RPi) is just an ingest adapter.

## Phases

| Phase | What |
|-------|------|
| 1 | Server + iPad source + motion detection + debug dashboard |
| 2 | Tiered alerts via Pushover to iPhone |
| 3 | On-demand live stream (WebRTC) |
| 4 | Hardening: heartbeat, baseline learning, adaptive thresholds, event log |
| 5 | Additional camera sources (RTSP/Arlo, Android) |

## Configuration

See `config/config.default.yaml` for all settings with documentation. Create `config/config.yaml` to override any value.

## Status

🚧 Phase 1 — In development
