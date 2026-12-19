# seedypod

Local, cloud-free control for Gardyn hydroponic towers. A Gardyn already has a Raspberry Pi inside; seedypod replaces the cloud subscription with software that runs on it. No account, no telemetry, no internet required. A sibling of [sleepypod](https://github.com/sleepypod).

> **Status:** the software stack is built and tested against a simulated tower. Nothing has run on a real Gardyn yet, so the pin map is unverified until hardware bring-up.

## Repositories

### [core](https://github.com/seedypod/core)

Everything that runs on the unit. **`hald`** is a small Rust daemon that owns the pins and buses (grow light, pump, dosing pumps, water level, climate, power monitor, cameras, button). Every actuator command goes through a safety guard: bounded runs, a dry-run interlock, over-temperature cutoff and latched faults. It publishes over MQTT with Home Assistant discovery. **Core** is a Hono + tRPC server with an OpenAPI facade, an MCP endpoint, light curves, pump cycles, grow-cycle reminders, per-pod tracking, camera growth trends and a React web UI.

**Stack:** Rust, TypeScript, Hono, tRPC, React, SQLite, Drizzle, MQTT

### [sensorpod](https://github.com/seedypod/sensorpod)

A standalone pH and conductivity monitor for the tank. **`sensorsd`** is a Rust daemon on its own Raspberry Pi that reads Atlas Scientific EZO circuits, keeps the history, and serves a page with charts, target ranges, a calibration wizard, top-off detection and advice on what to do about the water. It works with nothing else on the network. seedypod is one consumer: the box posts its readings to core's ingest endpoint, and anything else that speaks it can take them the same way. Try the [live demo](https://sensorpod.vercel.app), the real page on a simulated tank.

**Stack:** Rust, axum, SQLite, vanilla JS, three.js

### [seedypod.github.io](https://github.com/seedypod/seedypod.github.io)

Product guides and developer documentation: getting started, the user guide, the HAL contract, ADRs and the API reference.

## Ecosystem

```mermaid
graph TD
    subgraph Unit ["Gardyn (Raspberry Pi)"]
        HW["Light / Pump / Sensors / Cameras"]
        HALD["hald<br/><i>Rust</i>"]
        CORE["seedypod Core<br/><i>TypeScript</i>"]
    end

    SENSORPOD["sensorpod<br/><i>pH / EC box, Rust</i>"]
    BROWSER["Browser"]
    HA["Home Assistant"]
    AGENT["AI agent"]

    HALD --- HW
    HALD <-- "MQTT" --> CORE
    HALD <-- "MQTT discovery" --> HA
    BROWSER -- "HTTP / WebSocket" --> CORE
    HA <-- "MQTT" --> CORE
    AGENT -- "MCP" --> CORE
    SENSORPOD -- "HTTP readings" --> CORE
    BROWSER -- "HTTP" --> SENSORPOD
```

Everything stays on your LAN. Neither service on the unit makes outbound connections; sensorpod only reaches what you point it at, and GitHub when it updates itself.

## Getting Started

Read the [getting started guide](https://seedypod.github.io/getting-started/), or try the [live demo](https://seedypod.vercel.app) first. It runs the real web UI against a simulated tower in your browser. The [sensorpod demo](https://sensorpod.vercel.app) does the same for the water sensors box.
