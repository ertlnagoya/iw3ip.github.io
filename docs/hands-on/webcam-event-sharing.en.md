# Share detections, not raw frames

Take the events you built in [Detect with a USB webcam (OpenCV)](webcam.md) and share them through a consent check that uses a consent JSON (equivalent to a Consent VC).

> **What you'll do**: Send detection events to the platform and observe allow/deny by purpose
>
> **Prerequisites**: Part 1 (§1.1–§1.3) is done (this page uses mock data, so you can do it without a camera)
>
> **Keep running**: nothing needs to be running. This page starts the publisher. Keep the Quickstart IPFS stopped (it shares port 8080)
>
> **What you need**: PC only (this page uses mock data, so no USB webcam is used)
>
> **Time required**: approx. 30–45 min

!!! note "Where this page belongs"
    - This is section 2.1 of Part 2 (Stage 0) ([Hands-on](index.md#21-event-sharing--share-inferences-not-raw-frames-stage-0)). Pick just one of the two pages in 2.1. The other one is [Share disaster events](environment-disaster.md).
    - The "Next" link at the bottom of the page points to another option in the same group. Follow this page's Next steps section instead.
    - "Phase 1" and "Phase 2" on this page are development stages of the platform, not the learning order ([Hands-on](index.md#part-phase-stage)).
    - Previous page: section 1.3 of Part 1 ([Hands-on](index.md#13-trade-on-the-marketplace-v1-lane)). 1.4 is optional
    - Next page: [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) (2.2)

This hands-on is a **Phase 2: Event / Intelligence Sharing** extension of the existing [Detect with a USB webcam (OpenCV)](webcam.md).  
In Phase 1, the USB webcam sample detected `person_detected` and `possible_littering`, generated event files, and confirmed that they were registered as merchandise.  
This page moves to the next step: **sending detected events into the data-sharing platform and controlling sharing based on a consent JSON (equivalent to a Consent VC)**.

Pipeline:

`USB webcam -> webcam-bridge -> event -> Publisher -> Consent VC check -> Platform API / Audit Log`

webcam-bridge itself does not send to the publisher (it writes `.txt` files for mediator-owner). On this page you send an event of the same shape as the bridge would make with curl or mosquitto_pub.

## Shortest path

For a first pass, these four steps are enough.

1. start the publisher
2. register `consent_possible_littering.json`
3. send `possible_littering` with `purpose = community_cleaning`
4. inspect `/platform/ingest` and `/audit/logs`

Branches after that:

- If you only want the allowed path: you can finish once you have confirmed `allowed`
- To see how consent controls the outcome: also send the `advertising` case and confirm `denied`
- If you want to inspect the MQTT path too: finish with `mosquitto_pub`

## What this page helps you understand

- how a Phase 1 detection event becomes a Phase 2 sharing event
- what is kept and what is intentionally not shared for `possible_littering`
- how `allowed`, `denied`, and the audit log fit together

The diagram below shows how data moves on this page.

```mermaid
flowchart LR
  subgraph EDGE["Edge (PC)"]
    CAM["USB camera<br>video never leaves the PC"]
    BR["webcam-bridge<br>detects possible_littering"]
    EV["Event JSON<br>(simulated data on this page)"]
  end
  BRK["iw3ip-mosquitto<br>(MQTT broker)"]
  subgraph PUB["publisher (localhost:8080)"]
    SIM["POST /simulate/publish<br>purpose is given"]
    MQ["MQTT subscription<br>purpose defaults to research"]
    CHK{"Do dataset_id and purpose<br>match a registered consent?"}
    ING["/platform/ingest<br>(shared)"]
    DEN["Not shared<br>no_matching_consent"]
    AUD["/audit/logs<br>records allow / deny"]
  end
  CAM --> BR --> EV
  EV -->|"curl (HTTP)"| SIM
  EV -->|"mosquitto_pub"| BRK --> MQ
  SIM --> CHK
  MQ --> CHK
  CHK -->|"allowed"| ING
  CHK -->|"denied"| DEN
  ING --> AUD
  DEN --> AUD
  classDef allow fill:#e3f4e1,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class ING allow
  class DEN deny
```

The camera video stays on the PC; only the event JSON reaches the publisher. HTTP and MQTT go through the same check. An MQTT message cannot carry a `purpose`, so the publisher uses its default, `research`. The registered consent allows `research`, so the message in step 7 is recorded as `allow`.

## Common stumbling points

- it is easy to treat Phase 1 detection and Phase 2 sharing as one step, but they are separate
- changing only `purpose` can change the outcome, which is easy to miss at first
- checking only `/platform/ingest` hides the `denied` path

## Required environment

- you can run [Pull from Home Assistant (HA SSI Publisher)](ha-ssi-publisher.md)
- Docker / Docker Compose is available
- If the IPFS from the [Quickstart (run the stack)](../setup/quickstart.md) is still running, stop it first (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`); IPFS and the publisher both use port 8080
- `curl` is available

Matching sample files:

- `examples/consent_possible_littering.json`
- `examples/payload_possible_littering.json`

Exercise programs:

- [Problem program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/problem_program.py)
- [Answer program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/answer_program.py)
- [Exercise guide](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/README.md)

This exercise asks learners to write the code that sends a `possible_littering` event to `/simulate/publish`.  
The problem program makes it clear that a Phase 1 detection event becomes a Phase 2 condition-controlled sharing event.

## Scenario

Suppose a community camera detects possible littering in a public park.  
The system follows this policy:

- do not share the camera video itself
- share only the `possible_littering` event
- allow sharing for community cleaning or research
- deny sharing for advertising

The shared event may look like this:

```json
{
  "event_type": "possible_littering",
  "data": {
    "camera_id": "webcam-401",
    "location": "park-north",
    "object_class": "bottle",
    "confidence": 0.87
  },
  "ts": "2026-03-08T11:00:00Z",
  "source": "edge_inference"
}
```

When sent to `homeassistant/event/possible_littering`, the Publisher normalizes it to `dataset_id = home/event/possible_littering`.

The same event content is also available in `examples/payload_possible_littering.json` in the source repository.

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

This hands-on allows `home/event/possible_littering` only for `community_cleaning` and `research`.

The same consent content is also available in `examples/consent_possible_littering.json` in the source repository.

```bash
curl -X POST http://localhost:8080/consents \
  -H 'Content-Type: application/json' \
  -d '{
    "vc_id": "consent-littering-001",
    "subject_did": "did:example:park-community",
    "dataset_id": "home/event/possible_littering",
    "allowed_purposes": ["community_cleaning", "research"],
    "retention_days": 14,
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

The `...` part holds the registered consent (`"consent":{...}`).

Check:

```bash
curl http://localhost:8080/consents
```

!!! note "If you have done the HA Demo Simulator"
    `ha-demo-consent-littering-001`, registered in [Run the whole pipeline without hardware (HA Demo Simulator)](ha-demo-simulator.md), also allows `home/event/possible_littering` for `community_cleaning` and `research`. Consents persist across pages. If that consent remains, step 3 is `allowed` whether or not you did step 2. The `subject_did` in the audit row (step 6) shows which consent matched: `did:example:park-community` for the step 2 consent, `did:example:ha-demo-park-community` for the HA Demo one. To make sure the step 2 consent decides, delete the HA Demo one first with `curl -X DELETE http://localhost:8080/consents/ha-demo-consent-littering-001`.

At this point, the minimum setup for evaluating `possible_littering` is ready. The next step is to compare the same event under two different purposes.

## Phase 2: Compare allowed and denied

### 3. Reproduce an allowed case

Inject the littering event with `purpose = community_cleaning`.

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/possible_littering",
    "payload":{
      "event_type":"possible_littering",
      "data":{
        "camera_id":"webcam-401",
        "location":"park-north",
        "object_class":"bottle",
        "confidence":0.87
      },
      "ts":"2026-03-08T11:00:00Z",
      "source":"edge_inference"
    },
    "purpose":"community_cleaning"
  }'
```

Expected:

```json
{"status":"allowed","dataset_id":"home/event/possible_littering"}
```

### 4. Inspect what reached the Platform API

```bash
curl http://localhost:8080/platform/ingest
```

Checkpoints:

- `dataset_id` is `home/event/possible_littering`
- `purpose` is `community_cleaning`
- `payload.message_type` is `event`
- `payload.payload.event_type` is `possible_littering`

### 5. Reproduce a denied case

Send the same event again, but with `purpose = advertising`.

```bash
curl -X POST http://localhost:8080/simulate/publish \
  -H 'Content-Type: application/json' \
  -d '{
    "topic":"homeassistant/event/possible_littering",
    "payload":{
      "event_type":"possible_littering",
      "data":{
        "camera_id":"webcam-401",
        "location":"park-north",
        "object_class":"bottle",
        "confidence":0.87
      },
      "ts":"2026-03-08T11:01:00Z",
      "source":"edge_inference"
    },
    "purpose":"advertising"
  }'
```

Expected:

```json
{"status":"denied","dataset_id":"home/event/possible_littering","reason":"no_matching_consent"}
```

### 6. Check the audit logs

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

Audit rows are listed newest first. They persist across pages, so a larger limit also shows rows from earlier pages. Here, check that the two rows from steps 3 and 5 are at the top.

Checkpoints:

- both `allow` and `deny` are recorded
- `dataset_id` is `home/event/possible_littering`
- `purpose` is `community_cleaning` or `advertising`
- `message_hash` is recorded
- `subject_did` in the `allow` row is `did:example:park-community` (it matched the step 2 consent; if it is `did:example:ha-demo-park-community`, see the note in step 2)

### Try the same requests with the exercise program

Write the requests of steps 3 and 5 in Python. Complete `TODO 1` (`build_publish_request()`) in the [exercise program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/phase2_webcam_event_sharing/problem_program.py) and run it in the source code repository. `--purpose` sets the purpose.

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 examples/hands_on/phase2_webcam_event_sharing/problem_program.py --purpose community_cleaning
python3 examples/hands_on/phase2_webcam_event_sharing/problem_program.py --purpose advertising
```

Expected (first, then second):

```json
{
  "status": "allowed",
  "dataset_id": "home/event/possible_littering"
}
{
  "status": "denied",
  "dataset_id": "home/event/possible_littering",
  "reason": "no_matching_consent"
}
```

If `TODO 1` is still there, the program stops with `NotImplementedError`. If you get stuck, run the same commands with `answer_program.py` instead of `problem_program.py` and compare.

Finally, try the same sharing through the MQTT path.

## Phase 2: Confirm the same policy through MQTT

### 7. Try the MQTT path as well

```bash
docker exec -i iw3ip-mosquitto mosquitto_pub \
  -h localhost -p 1883 \
  -t homeassistant/event/possible_littering \
  -m '{"event_type":"possible_littering","data":{"camera_id":"webcam-401","location":"park-north","object_class":"bottle","confidence":0.87},"ts":"2026-03-08T11:02:00Z","source":"edge_inference"}'
```

Then check the audit logs again. The top (newest) row is the event you just sent.

```bash
curl 'http://localhost:8080/audit/logs?limit=3'
```

## What changed from Phase 1

In the Phase 1 USB webcam sample, the main focus was:

1. detect a situation with the camera
2. create an event file
3. register it as merchandise

In this Phase 2 sample, the focus shifts to:

1. generate an event at the edge
2. decide whether that event may be shared
3. share only the permitted event
4. keep an auditable record of the sharing decision


## Success criteria

- `home/event/possible_littering` is handled as an event-sharing dataset
- `community_cleaning` becomes `allowed`
- `advertising` becomes `denied`
- allowed events appear in `/platform/ingest`
- `allow` / `deny` records appear in `/audit/logs`

## Extension directions

1. combine `person_detected` and `possible_littering` to define richer sharing conditions
2. split sharing destinations across community cleaning, research, and municipality workflows
3. make the policy explicit that raw video is not shared and only events are shared
4. connect the results to the mobile viewer app for event lists and notifications

## Next steps

One page from 2.1 is enough. Next is [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) in 2.2 ([Hands-on](index.md#22-add-consent-consent-vc-stage-1)).

- You can keep the publisher running. Step 1 of the next page starts it again with the `ssi-wallet` profile.
- Keep the Quickstart IPFS stopped. IPFS and the publisher both use port 8080.
- After you finish Stage 1, you can also try the appendix at the bottom of this page.

If you stop here, stop the publisher with `cd ~/program/Blockchain_IoT_Marketplace && docker compose -f infra/docker-compose.yml down`.

## Appendix: wallet-mode authorization

This appendix is optional. It uses [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) (Stage 1), so try it after you finish Stage 1. You can come back to this page after Stage 1.

The main flow registers `consent_possible_littering.json` via POST to
`/consents`, which stores the consent as plain JSON on the publisher.
The hands-on [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) takes a different
route: the participant's phone wallet holds a VC and presents it via
OID4VP.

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
consent is transmitted.

### How to try it (sketch)

A PolicyToken becomes invalid after one use, so it does not suit
authorizing a continuous stream of MQTT events through the wallet. Here,
send **one event** with curl:

A phone wallet cannot reach the PC's `localhost`, so open the URLs below in a PC browser with `<HOST_IP>` replaced by the PC's LAN IP (see [Hands-on](index.md#host-ip) for how to find it).

First, restart with the `ssi-wallet` profile. Add `PLATFORM_INGEST_READ_ENABLED=true` if you want to see the ingested rows with `GET /platform/ingest`. Step 1 of Stage 1 already restarted the publisher, so the rows written in the main flow are already gone.

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ssi-wallet up --build -d
```

1. Issue and present a ConsentVC for `dataset_id=home/event/possible_littering`
   following §4–§5 of [Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md) (allowed purposes are
   `community_cleaning`, `research`, or `planning`) and obtain a PolicyToken. Issue the ConsentVC:
   ```
   http://<HOST_IP>:8080/issuer/offer?type=ConsentVC&dataset_id=home/event/possible_littering&purpose=community_cleaning
   ```
   After the wallet receives it, present it:
   ```
   http://<HOST_IP>:8080/verifier/request?dataset_id=home/event/possible_littering&purpose=community_cleaning
   ```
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
2. POST a Stage-0-shaped event with the PolicyToken in the Bearer header:
   ```bash
   curl -X POST http://localhost:8080/platform/ingest \
     -H "Authorization: Bearer $POLICY" \
     -H "Content-Type: application/json" \
     -d '{
       "dataset_id":"home/event/possible_littering",
       "purpose":"community_cleaning",
       "event_type":"possible_littering",
       "data":{"camera_id":"webcam-401","location":"park-north","object_class":"bottle","confidence":0.87},
       "ts":"2026-04-28T11:02:00Z",
       "source":"edge_inference"
     }'
   ```
3. Confirm `/audit/logs` shows `reason=policy_token_consumed:<jti>`

When you are done, stop the publisher. Without `--profile ssi-wallet`, `iw3ip-verifier-sidecar`, started by that profile, keeps running.

```bash
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile ssi-wallet down
```

### Notes

- A ConsentVC PD for `home/event/possible_littering`
  ([consent-possible-littering.json](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/ssi_wallet/consent-possible-littering.json))
  is registered on the publisher, so the wallet flow ingests the
  same event shape (camera_id / location / object_class) that the
  main flow uses
- Continuous MQTT under wallet mode requires an **M2M token usable any number of times within its TTL
  (ServiceVC)**, covered by [Authenticate machines (Service VC / Stage 4 prep)](ha-ssi-service.md).

### Related

- Protecting the read side with a VC: [Authenticate the viewer (Viewer VC / Stage 3)](ha-ssi-viewer.md)
