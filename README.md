# Smart University Computer Labs IoT Simulation

This project implements the course brief as a simulated smart-campus IoT system for university computer labs. It runs virtual lab sensors, publishes MQTT telemetry, processes readings, stores data in SQLite, and shows a live Flask dashboard with charts, alerts, device health, and wireless-model metrics.

## Architecture

Virtual Zigbee-like lab sensors -> Mosquitto MQTT broker -> Python subscriber and rules -> SQLite -> Flask dashboard.

The simulated labs are:

- Programming Lab
- Networking Lab
- AI Lab
- Exam Lab

The selected wireless model is IEEE 802.15.4 / Zigbee-like communication because it fits short-range, low-power lab sensors better than Wi-Fi or LoRaWAN.

Each lab also has a simulated bidirectional IR door counter. It uses two virtual door beams to estimate direction: beam A then beam B means entering, while beam B then beam A means leaving. The simulator publishes entry and exit counts, then calculates:

```text
occupancyCount = previousOccupancy + doorEntryCount - doorExitCount
```

## Run

```bash
docker compose up
```

Open the dashboard:

```text
http://localhost:5000
```

The MQTT broker is exposed on `localhost:1883`.

Demo credentials are in `.env`:

```text
MQTT_USERNAME=iot_team
MQTT_PASSWORD=iot_demo_pass
```

For a real deployment, change these values and update `mosquitto/config/acl` if the username changes.

## MQTT Topic and Payload

Topic pattern:

```text
campus/it/{lab_id}/{device_id}/telemetry
```

Required payload fields:

```json
{
  "deviceId": "zigbee-prog-01",
  "labId": "programming-lab",
  "timestamp": "2026-07-02T19:45:00+00:00",
  "temperatureC": 24.5,
  "humidityPct": 44.0,
  "occupancyCount": 18,
  "occupancySource": "bidirectional_ir_door_counter",
  "doorCounterType": "two_beam_ir_direction_counter",
  "doorEntryCount": 3,
  "doorExitCount": 1,
  "doorNetChange": 2,
  "lightLux": 420.0,
  "co2Ppm": 760.0,
  "batteryPct": 91.0,
  "rssiDbm": -62.0,
  "seq": 7,
  "status": "ok"
}
```

The simulator also includes `wirelessType`, `gatewayId`, `packetDelayMs`, and `packetLossPct`.

## Dashboard APIs

- `GET /api/scenario` - lab definitions and wireless choice
- `GET /api/latest` - latest reading per device and device health
- `GET /api/history?limit=120` - recent readings for charts
- `GET /api/alerts` - recent rule alerts
- `GET /api/validation-errors` - rejected payloads
- `GET /api/wireless-summary` - delay, packet loss, RSSI, battery, and sequence summary
- `GET /health` - database, MQTT subscriber, and device health

## Manual Test Payloads

Run these from inside the app container:

```bash
docker compose exec app python scripts/publish_test_payload.py high-temp
docker compose exec app python scripts/publish_test_payload.py co2
docker compose exec app python scripts/publish_test_payload.py lights
docker compose exec app python scripts/publish_test_payload.py missing-field
```

## Local Core Tests

The core validation and alert rules use only the Python standard library:

```bash
python3 -m unittest discover -s tests
```

## Security Controls

- MQTT username/password
- Mosquitto topic ACL for `campus/it/#`
- Structured payload validation
- Sanitized error/log text
- Reconnect behavior after broker interruption

## Deliverable Files

- `docker-compose.yml` - repeatable runtime stack
- `Dockerfile` - optional custom image build for environments with Docker Buildx
- `simulator/device_simulator.py` - virtual devices and Zigbee-like network model
- `app/` - Flask dashboard, MQTT subscriber, storage, validation, and rules
- `tests/test_cases.md` - documented course test cases
- `docs/report_outline.md` - final technical report outline
- `docs/demo_script.md` - 5 to 8 minute demo guide
- `docs/evidence.md` - dashboard screenshot and MQTT/API evidence notes
- `docs/screenshots/dashboard.png` - captured dashboard screenshot

## Troubleshooting

If the dashboard says MQTT is reconnecting, check the broker:

```bash
docker compose logs mqtt
```

If no readings appear, check the simulator:

```bash
docker compose logs simulator
```

If the username in `.env` is changed, update `mosquitto/config/acl` to match it.
