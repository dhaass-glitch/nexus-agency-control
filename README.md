# NEXUS · AI Agency Control

A mission-control command center for orchestrating multiple AI-powered agencies from a single interface. Built with a SpaceX/Tesla-inspired aesthetic — animated telemetry, live data readouts, and cinematic polish.

![status](https://img.shields.io/badge/status-live-34d399) ![agents](https://img.shields.io/badge/agents-22-22d3ee)

## What it does

NEXUS is the top-level hub that ties together your fleet of autonomous AI agencies. Each agency runs as its own full-stack app; NEXUS embeds them, monitors them, and gives you one control surface.

### Live divisions
- **📡 Marketing Division** — 16 agents across Content, Paid Media, Social, and Growth (`localhost:5175`)
- **⬡ Engineering Division** — 6 agents across Frontend, Backend, QA, DevOps (`localhost:5174`)

### Provisioning (stubbed, ready to build)
- ⚖ Legal · ◈ Finance · ◐ Design · ⬢ Sales

## Features

- **Live telemetry** — polls each agency's API every 4s for active agents and delivered assets
- **Utilization ring** — real-time fleet capacity gauge
- **Collapsible command rail** — icon-only by default, expands on hover
- **In-frame agency views** — enter any command center without leaving the hub
- **Activity ticker + sparklines** — ambient status at a glance
- **Zero build step** — single self-contained `index.html`

## Run it

```bash
# Serve the hub (any static server works)
node -e "const http=require('http'),fs=require('fs');http.createServer((q,s)=>{s.writeHead(200,{'Content-Type':'text/html'});s.end(fs.readFileSync('index.html'))}).listen(5200,()=>console.log('NEXUS on http://localhost:5200'))"
```

Then start the agency backends + clients they point to:
- Marketing: `localhost:5175` (UI) / `localhost:3101` (API)
- Engineering: `localhost:5174` (UI) / `localhost:3456` (API)

Open **http://localhost:5200**.

## Stack

Pure HTML/CSS/JS. No framework, no dependencies. Fonts: Chakra Petch, JetBrains Mono, Inter.

---

Built by David Haass with [Claude Code](https://claude.com/claude-code).
