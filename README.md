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

## Monitoring & metrics

The app tracks its own usage, alert quality and reliability so you can measure
whether it's actually helping. Tap **View stats** on the home screen for a
dashboard covering:

- **Usage** — nights used, camera/monitor sessions, session duration, live-view opens
- **Retention** — nights this week vs last week, repeating-user signal
- **Alert quality** — loud alerts fired, false-alarm rate, average time to respond, missed events, and the tier distribution (stirring / waking / urgent)
- **Reliability** — connection uptime & drops, detection-pipeline health (frames analysed), detection uptime, and battery level on the camera device

Two one-tap buttons on the monitor feed ground-truth alert quality (no prompts):

- **🏃 I went in** — logs that you went to the baby. Pressed with no alert active, it's counted as a *missed event*; pressed during an alert, it confirms the alert was right.
- **💀 False alarm** — marks the current alert as a false positive.

**Privacy:** all metrics are stored **only on the device** (localStorage). No
video, audio, snapshots, room codes or feedback text are ever recorded as
metrics. Cross-household telemetry is **opt-in and off by default**; when
enabled it sends only anonymous aggregate counters (an anonymous install id +
per-day totals) to an `https` endpoint you configure.

## Feedback

An always-available **💬 Send feedback** button (home screen, monitor feed and
stats screen) lets the user leave feedback whenever they want — no prompts, no
"did you sleep better?" questions. Feedback is stored locally and, if a
`feedback.endpoint` is configured, also sent there.

## Configuration

See `config/config.default.yaml` for all settings with documentation (including
the new `metrics` and `feedback` sections). Create `config/config.yaml` to
override any value.

## Status

🚧 Phase 1 — In development
