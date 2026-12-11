# Share disaster events

Share disaster events that a river sensor judged at the edge, under the conditions of a consent.

> **What you'll do**: Emit disaster events from mock data, share, observe
>
> **Prerequisites**: Part 1 (§1.1–§1.3) is done (this page uses mock data, so you can do it without a camera)
>
> **Keep running**: nothing needs to be running. This page starts the publisher. Keep the Quickstart IPFS stopped (it shares port 8080)
>
> **What you need**: PC only
>
> **Time required**: approx. 30–45 min

!!! note "Where this page belongs"
    - This is section 2.1 of Part 2 (Stage 0) ([Hands-on](index.md#21-event-sharing--share-inferences-not-raw-frames-stage-0)). Pick just one of the two pages in 2.1. The other one is [Share detections, not raw frames](webcam-event-sharing.md).
    - "Phase 1" and "Phase 2" on this page are development stages of the platform, not the learning order ([Hands-on](index.md#part-phase-stage)).
    - Previous page: section 1.3 of Part 1 ([Hands-on](index.md#13-trade-on-the-marketplace-v1-lane)). 1.4 is optional
    - Next page: [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) (2.2)

This hands-on is designed as a minimal **Phase 2: Event / Intelligence Sharing** exercise.  
Instead of sharing camera images or raw sensor streams, it shares disaster-related events generated at the edge.

This page uses the existing HA SSI Publisher as the base and reproduces the following flow with simulated data:

`simulated sensor / edge inference -> disaster event -> Consent VC check -> allow / deny -> audit log`

## Shortest path

For a first pass, these four steps are enough.

1. start the publisher
2. register `consent_flood_risk_high.json`
3. send `flood_risk_high` with `purpose = disaster_response`
4. inspect `/platform/ingest` and `/audit/logs`

Branches after that:

- If you only want to confirm the allowed path: you can finish once you have confirmed `allowed`
- If you want to understand consent properly: also send `advertising` and confirm the denied case
- If you want to inspect the MQTT path too: finish with `mosquitto_pub`

## What this page helps you understand

- why Phase 2 moves from raw-data sharing to event sharing
- how `flood_risk_high` becomes `allowed` or `denied`
- how to read `/platform/ingest` and `/audit/logs` separately

The diagram below shows how the publisher decides whether to share an event.

```mermaid
flowchart TB
  IN["Receive an event<br>topic: homeassistant/event/flood_risk_high"]
  NORM["Convert to dataset_id<br>home/event/flood_risk_high"]
  Q1{"Is a consent registered<br>for this dataset_id?"}
  Q2{"Is purpose in<br>allowed_purposes?"}
  Q3{"Is now between<br>valid_from and valid_to?"}
  OK["allowed<br>forwarded to /platform/ingest"]
  NG["denied<br>reason: no_matching_consent"]
  AUD["/audit/logs<br>records allow / deny"]
  IN --> NORM --> Q1
  Q1 -->|"yes"| Q2
  Q1 -->|"no"| NG
  Q2 -->|"yes"| Q3
  Q2 -->|"no"| NG
  Q3 -->|"yes"| OK
  Q3 -->|"no"| NG
  OK --> AUD
  NG --> AUD
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class OK allow
  class NG deny
```

With the consent on this page, `disaster_response` is allowed and `advertising` is denied at the check "Is purpose in allowed_purposes?". An event sent over MQTT carries no `purpose`, so it is checked with the publisher's default, `research`.

## Common pitfalls

- `dataset_id` and `event_type` are easy to mix up
- the `purpose` in the request must match `allowed_purposes` in the registered consent
- `allowed` results show up in `/platform/ingest`, `denied` ones only in `/audit/logs`

## Required environment

- you can run [Pull from Home Assistant (HA SSI Publisher)](ha-ssi-publisher.md)
- Docker / Docker Compose is available
- If the IPFS from the [Quickstart (run the stack)](../setup/quickstart.md) is still running, stop it first (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`); IPFS and the publisher both use port 8080
- `curl` is available

This hands-on assumes the source-code repository `Blockchain_IoT_Marketplace` on the `main` branch.

Matching sample files:

- `examples/consent_flood_risk_high.json`
- `examples/payload_flood_risk_high.json`

Exercise programs:

- [Problem program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/problem_program.py)
- [Answer program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/answer_program.py)
- [Exercise guide](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/README.md)

This exercise asks learners to complete the request that sends a `flood_risk_high` event to `/simulate/publish`.  
The problem program makes the `allowed` / `denied` difference visible in code by changing only the `purpose`.

## Scenario

Assume an edge sensor near a river generates a `flood_risk_high` event based on rising water level and surrounding conditions.  
The event may be shared for municipal disaster response or research, but should not be shared for advertising.

Instead of the sensor's time series, we share the result of the judgement as an event like this. Note that this example event still includes the water level at the time of the judgement, `water_level_m`:

```json
{
  "event_type": "flood_risk_high",
  "data": {
    "sensor_id": "river-west-01",
    "location": "west_river_area",
    "water_level_m": 1.82,
    "severity": "high"
  },
  "ts": "2026-03-08T10:15:05Z",
  "source": "edge_inference"
}
```

When this event is sent to `homeassistant/event/flood_risk_high`, the Publisher normalizes it to `dataset_id = home/event/flood_risk_high`.

The same event content is also available in `examples/payload_flood_risk_high.json` in the source repository.

## Phase 2: Prepare the event-sharing baseline

### 1. Start the services

Run the following in the source-code repository. `PLATFORM_INGEST_READ_ENABLED=true` enables `GET /platform/ingest`, which this page uses to inspect ingested data. It is a demo-only API that returns every row without authentication and is disabled (404) unless set. From Stage 3 of Part 2 (authenticating the data viewer) onward, reads use a token obtained by presenting a VC.

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml up --build -d
```

Health check:

```bash
curl http://localhost:8080/health
```

Expected:

```json
{"status":"ok","service":"publisher"}
```

### 2. Register the consent JSON for this hands-on (equivalent to a Consent VC)

The content is equivalent to a Consent VC, but here you register the JSON directly at `/consents` and no VC signature is verified. VCs are first used in 2.2.

This hands-on allows `home/event/flood_risk_high` only for `disaster_response` and `research`.

The same consent content is also available in `examples/consent_flood_risk_high.json` in the source repository.

```bash
curl -X POST http://localhost:8080/consents \
  -H 'Content-Type: application/json' \
  -d '{
    "vc_id": "consent-flood-risk-001",
    "subject_did": "did:example:river-community",
    "dataset_id": "home/event/flood_risk_high",
    "allowed_purposes": ["disaster_response", "research"],
    "retention_days": 30,
    "reshare_allowed": false,
    "valid_from": "2026-02-01T00:00:00Z",
    "valid_to": "2030-12-31T23:59:59Z",
    "signature": "PLACEHOLDER"
  }'
```

Expected:

```json
{"status":"stored", ...}
```

Check:

```bash
curl http://localhost:8080/consents
```

!!! note "If you have done the HA Demo Simulator"
    `ha-demo-consent-flood-001`, registered in [Run the whole pipeline without hardware (HA Demo Simulator)](ha-demo-simulator.md), also allows `home/event/flood_risk_high` for `disaster_response` and `research`. Consents persist across pages. If that consent remains, step 3 is `allowed` whether or not you did step 2. The `subject_did` in the audit row (step 6) shows which consent matched: `did:example:river-community` for the step 2 consent, `did:example:ha-demo-river-community` for the HA Demo one. To make sure the step 2 consent decides, delete the HA Demo one first with `curl -X DELETE http://localhost:8080/consents/ha-demo-consent-flood-001`.

At this point, the minimum setup for evaluating `flood_risk_high` is ready. The next step is to send the same event under two different purposes and compare the result.

## Phase 2: Compare allowed and denied

### 3. Reproduce an allowed case

Inject a disaster event with `purpose = disaster_response`.

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/flood_risk_high",
    "payload":{
      "event_type":"flood_risk_high",
      "data":{
        "sensor_id":"river-west-01",
        "location":"west_river_area",
        "water_level_m":1.82,
        "severity":"high"
      },
      "ts":"2026-03-08T10:15:05Z",
      "source":"edge_inference"
    },
    "purpose":"disaster_response"
  }'
```

Expected:

```json
{"status":"allowed","dataset_id":"home/event/flood_risk_high"}
```

### 4. Inspect what reached the Platform API

If the event is allowed, it is forwarded to the dummy Platform API inside the Publisher.

```bash
curl http://localhost:8080/platform/ingest
```

Checkpoints:

- `dataset_id` is `home/event/flood_risk_high`
- `purpose` is `disaster_response`
- `payload.message_type` is `event`
- `payload.payload.event_type` is `flood_risk_high`

### 5. Reproduce a denied case

Now send the same event with `purpose = advertising`.

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/flood_risk_high",
    "payload":{
      "event_type":"flood_risk_high",
      "data":{
        "sensor_id":"river-west-01",
        "location":"west_river_area",
        "water_level_m":1.82,
        "severity":"high"
      },
      "ts":"2026-03-08T10:16:05Z",
      "source":"edge_inference"
    },
    "purpose":"advertising"
  }'
```

Expected:

```json
{"status":"denied","dataset_id":"home/event/flood_risk_high","reason":"no_matching_consent"}
```

### 6. Check the audit logs

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

Audit rows are listed newest first. They persist across pages, so a larger limit also shows rows from earlier pages. Here, check that the two rows from steps 3 and 5 are at the top.

Checkpoints:

- both `allow` and `deny` are recorded
- `dataset_id` is `home/event/flood_risk_high`
- `purpose` is `disaster_response` or `advertising`
- `message_hash` is recorded
- `subject_did` in the `allow` row is `did:example:river-community` (it matched the step 2 consent; if it is `did:example:ha-demo-river-community`, see the note in step 2)

### Try the same requests with the exercise program

Write the requests of steps 3 and 5 in Python. Complete `TODO 1` (`build_publish_request()`) in the [exercise program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_environment_disaster/problem_program.py) and run it in the source code repository. `--purpose` sets the purpose.

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 examples/hands_on/phase2_environment_disaster/problem_program.py --purpose disaster_response
python3 examples/hands_on/phase2_environment_disaster/problem_program.py --purpose advertising
```

Expected (first, then second):

```json
{
  "status": "allowed",
  "dataset_id": "home/event/flood_risk_high"
}
{
  "status": "denied",
  "dataset_id": "home/event/flood_risk_high",
  "reason": "no_matching_consent"
}
```

If `TODO 1` is still there, the program stops with `NotImplementedError`. If you get stuck, run the same commands with `answer_program.py` instead of `problem_program.py` and compare.

Finally, confirm the same behavior through the MQTT path.

## Phase 2: Confirm the same policy through MQTT

### 7. Try the MQTT path as well

You can reproduce the same event-sharing flow through MQTT instead of HTTP simulation.

```bash
docker exec -i iw3ip-mosquitto mosquitto_pub \
  -h localhost -p 1883 \
  -t homeassistant/event/flood_risk_high \
  -m '{"event_type":"flood_risk_high","data":{"sensor_id":"river-west-01","location":"west_river_area","water_level_m":1.82,"severity":"high"},"ts":"2026-03-08T10:17:05Z","source":"edge_inference"}'
```

Then check the audit logs again. The top (newest) row is the event you just sent.

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

## Success criteria

This hands-on is successful if you can confirm all of the following:

- `home/event/flood_risk_high` is handled as an event-sharing dataset
- `disaster_response` becomes `allowed`
- `advertising` becomes `denied`
- allowed events appear in `/platform/ingest`
- both allow and deny outcomes appear in `/audit/logs`

## Why this is Phase 2

Phase 1 focused mainly on state data such as temperature and power.  
This hands-on moves to the next step: **sharing events interpreted at the edge instead of sharing raw data directly**.

The focus therefore changes as follows:

- Phase 1: `state` and raw-like data
- Phase 2: `event` and inference-oriented outputs

## Natural extensions

1. add `high_co2` or `abnormal_vibration` using the same pattern
2. drop the water level (`water_level_m`) from the event and share only the judgement (the current example event includes it)
3. connect the events to map visualization or notification apps
4. split Consent VCs by sharing destination

## Next steps

One page from 2.1 is enough. Next is [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) in 2.2 ([Hands-on](index.md#22-add-consent-consent-vc-stage-1)).

- You can keep the publisher running. Step 1 of the next page starts it again with the `ssi-wallet` profile.
- Keep the Quickstart IPFS stopped. IPFS and the publisher both use port 8080.
- After you finish Stage 1, you can also try the appendix at the bottom of this page.

If you stop here, stop the publisher with `cd ~/program/Blockchain_IoT_Marketplace && docker compose -f infra/docker-compose.yml down`.

## Appendix: wallet-mode authorization

This appendix is optional. It uses [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) (Stage 1), so try it after you finish Stage 1. You can come back to this page after Stage 1.

The main flow registers `consent_flood_risk_high.json` via POST to
`/consents`, which stores the consent as plain JSON on the publisher.
The hands-on [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) takes a different
route: residents or observers hold a VC in their phone wallet and present
it via OID4VP. The publisher ships ConsentVC PDs for both
`home/event/flood_risk_high` (matches the main flow exactly) and
`home/env/flood_risk_high`, so disaster events can be gated through
the wallet using the same dataset as the main hands-on.

### What's the same, what's different

| Aspect | Main flow (`/consents` JSON) | Wallet mode (Stage 1: ConsentVC) |
| --- | --- | --- |
| Consent storage | publisher server | mobile wallet |
| Transport | JSON POST | OID4VP (QR / deeplink) |
| Validity window | `valid_to` TTL | short-lived PolicyToken per presentation (5 min, single-use) |
| Revocation | DELETE `/consents` | drop from wallet (revoke is not implemented) |
| Audit log | `purpose` / `dataset_id` | also `holder_did` / `vc_hash` |

Both decide by `dataset_id` and `purpose`, but at different times. The
main flow checks the consent on every send; wallet mode checks the VC's
`allowed_purposes` once, when the VC is presented. At ingest, only the
token and the `dataset_id` are checked. The other differences are whether
the consenter's identity is backed by a verifiable credential and how the
consent is delivered.

### How to try it (sketch)

Gating every MQTT event through the wallet doesn't fit PolicyToken's
single-use semantics. Instead, we recommend sending **one event** with
curl:

A phone wallet cannot reach the PC's `localhost`, so open the URLs below in a PC browser with `<HOST_IP>` replaced by the PC's LAN IP (see [Hands-on](index.md#host-ip) for how to find it).

First, restart with the `ssi-wallet` profile. Add `PLATFORM_INGEST_READ_ENABLED=true` if you want to see the ingested rows with `GET /platform/ingest`. Step 1 of Stage 1 already restarted the publisher, so the rows written in the main flow are already gone.

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ssi-wallet up --build -d
```

1. Issue a ConsentVC for the same dataset the main flow uses:
   ```
   http://<HOST_IP>:8080/issuer/offer?type=ConsentVC&dataset_id=home/event/flood_risk_high&purpose=disaster_response
   ```
   (allowed purposes: `disaster_response`, `safety`, `emergency_planning`)
2. Receive in the wallet, then present:
   ```
   http://<HOST_IP>:8080/verifier/request?dataset_id=home/event/flood_risk_high&purpose=disaster_response
   ```
3. Take the PolicyToken and POST a Stage-0-shaped event.
   The PolicyToken is the value after `token=` on the `policy_token_issued` line in the publisher log. Copy it into `POLICY` (valid for 5 minutes):
   ```bash
   cd ~/program/Blockchain_IoT_Marketplace
   docker compose -f infra/docker-compose.yml logs publisher 2>&1 | grep policy_token_issued | tail -n 1
   ```
   Replace `<value after token=>` with the value after `token=` that is printed, and run:
   ```bash
   POLICY='<value after token=>'
   ```
   If 5 minutes have passed or `policy_token_expired` is returned, redo the presentation and use the `token=` value from the last line printed above.
   ```bash
   curl -X POST http://localhost:8080/platform/ingest \
     -H "Authorization: Bearer $POLICY" \
     -H "Content-Type: application/json" \
     -d '{
       "dataset_id":"home/event/flood_risk_high",
       "purpose":"disaster_response",
       "event_type":"flood_risk_high",
       "data":{"sensor_id":"river-west-01","location":"west_river_area","water_level_m":1.82,"severity":"high"},
       "ts":"2026-04-28T10:17:05Z",
       "source":"edge_inference"
     }'
   ```
4. Confirm `/audit/logs` shows `reason=policy_token_consumed:<jti>`

When you are done, stop the publisher. Without `--profile ssi-wallet`, `iw3ip-verifier-sidecar`, started by that profile, keeps running.

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet down
```

### Notes

- A ConsentVC PD for `home/event/flood_risk_high`
  ([consent-event-flood-risk-high.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/consent-event-flood-risk-high.json))
  is registered, so the wallet flow ingests the exact same event
  shape (sensor_id / water_level_m / severity) that the main flow uses.
- Continuous MQTT under wallet mode requires an **M2M token usable any number of times within its TTL
  (ServiceVC)**, which is covered in [Authenticate machines (Service VC / Stage 4 prep)](ha-ssi-service.md).

### Related

- Symmetric read-side gating: [Authenticate the viewer (Viewer VC / Stage 3)](ha-ssi-viewer.md)
