# IoT StressBed

**English** · [Português](README.pt-BR.md)

An undergraduate research testbed that compares two ways of running an MQTT broker: **open MQTT** (port 1883, no encryption and no authentication) and **MQTTS with mTLS** (port 8883, where clients need a certificate and a password). Both brokers run side by side, with the same load and the same resource limits, and receive the same attacks.

It measures three things: whether an outsider can read the messages, whether an outsider can publish forged sensor readings, and how the broker holds up under denial-of-service attacks.

## Results so far

| Test | Open MQTT | MQTTS with mTLS | Source |
|---|---|---|---|
| Injection of forged readings, without credentials | accepted: 100% of the connections | rejected | [PR #34](https://github.com/victor-lis-bronzo/iot-stressbed/pull/34) |
| Connection flood, 50 connections | 50 of 50 established | not recorded | [PR #34](https://github.com/victor-lis-bronzo/iot-stressbed/pull/34) |

| Interception: a subscriber without credentials on the open broker | Sent | Captured and stored |
|---|---|---|
| Burst | 1,000 | 1,000 |
| Message flood, 467 msg/s | 4,671 | 4,671 |
| Message flood, 3,074 msg/s | 30,740 | 30,740 |

The second table comes from [ADR-0011](docs/adr/0011-nanosecond-telemetry-timestamps.en.md), which also explains a bug that used to hide up to 72% of the messages under load.

These are single runs made to validate the platform, not the final analysis. The comparison of the availability attacks and the packet entropy measurement ([protocol](docs/experiment-protocol.md), in Portuguese) have no recorded results yet.

## The experiments

- **Track A, confidentiality and integrity.** Eavesdropping: the `capture` module of the API subscribes to `#` like a malicious client would, and records everything it can read. Injection: a Python script publishes forged readings to the topic of the legitimate sensor.
- **Track B, availability.** Connection flood, message flood, and malformed or giant payloads, sent from an isolated `attacker` container.

Each attack runs against the open broker and then against the secure one, which is the control group.

## Architecture

```mermaid
flowchart LR
    S["mock-sensor<br>(simulated telemetry)"] --> P & E
    X["attacker<br>(Python + Paho)"] --> P & E
    P["mosquitto-plain<br>1883, open"] --> A
    E["mosquitto-secure<br>8883, mTLS + password"] --> A
    A["API (NestJS)<br>capture, experiments, metrics"] --> PG[(PostgreSQL)]
    A --> I[(InfluxDB)]
    T[Telegraf] -- broker CPU, memory, network --> I
    I --> G[Grafana]
    A <--> W["Web (Next.js)<br>live view, attack console"]
```

- Broker metrics are collected by Telegraf, on a path independent from the API, so a broken API does not hide a broken broker.
- CPU, memory and process limits keep the attacked broker from taking the measuring tools down with it.
- **Telemetry is simulated.** The `mock-sensor` service publishes it. Firmware for a physical ESP32 is future work, and `firmware/` has no code yet.

Main decisions, in English: [ADR-0007, mTLS on the secure broker](docs/adr/0007-mtls-on-secure-broker.en.md) and [ADR-0011, nanosecond timestamps](docs/adr/0011-nanosecond-telemetry-timestamps.en.md). The [other ADRs](docs/adr) and guides are in Portuguese.

## Stack

| Layer | Technology |
|---|---|
| API | NestJS 10, TypeORM, MQTT.js, Socket.IO, JWT |
| Web | Next.js 16, React 19, Auth.js v5, React Query, Tailwind 4 |
| Attacks | Python, `paho-mqtt`, `pytest` |
| Brokers | Eclipse Mosquitto 2.0.20 |
| Observability | InfluxDB 2.7, Telegraf 1.34, Grafana 11.6 |
| Application state | PostgreSQL 16 |

## Running it

You only need Docker with Compose.

```bash
docker compose up                                        # everything, certificates included
docker compose --profile dev-tools up -d mock-sensor     # simulated telemetry
```

This downloads prebuilt images. Use `docker compose up --build` to build from the code. No `.env` is needed; copy `.env.example` only to change the defaults.

| Port | Service |
|---|---|
| 1883 | Open broker |
| 8883 | Secure broker |
| 3000 | API |
| 3001 | Grafana |
| 3002 | Web |

Run an attack from the web console, or from the terminal as the guides show: [getting started](docs/getting-started.md), [Track A](docs/track-a-guide.md), [Track B](docs/track-b-guide.md).

## Status

| Phase | Scope | Status |
|---|---|---|
| 0.5 | Infrastructure: TLS, brokers, observability, resource isolation | Done |
| 1 | Baseline: API, simulated publisher, live dashboard | Done |
| 2 | Track A: interception and injection | Done |
| 3 | Instrumentation: Telegraf and Grafana | Done |
| 4 | Track B: denial of service and attack console | Almost done |
| 5 | Data analysis | In progress |
| – | ESP32 firmware | Future work |

## Out of scope

- This is not a production IoT platform.
- It does not attack third-party brokers. Everything runs on a local Docker network.
- It covers no other IoT protocols, such as CoAP or AMQP.

## AI-assisted development

The project was built with AI-native development: modeling, architecture and implementation were done together with Claude (Anthropic) and the Antigravity IDE. The author set the goals, validated the architecture decisions and reviewed each step.

## License

[MIT](LICENSE)
