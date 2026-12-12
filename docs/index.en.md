---
title: IW3IP Documentation
---

# IoTxWeb3 Intelligence Platform (IW3IP) Documentation

This documentation site brings together the IW3IP overview, implementation examples, and hands-on instructions.

## Intended readers

- Undergraduate students studying computing or information systems
- Instructors and TAs running practical sessions

Participants should start from the [Learning Roadmap (for beginners)](foundations/roadmap.md), and instructors and TAs from the [Course Guide](foundations/course-guide.md).

## What This Site Covers

You can work through the material in order, from the foundations through hands-on Parts 1–3 (the basic IoT data path; consent, conditional sharing and tiered access; AI that interprets requests). Design specs are also included for when you want to know how things work in detail.

- Foundations:
  - blockchain
  - Hardhat
  - SSI / DID / VC
- Practice:
  - quickstart
  - hands-on samples
  - troubleshooting

External websites and papers are for looking up standards, technical detail and research background.

## Site structure

Each section has a different purpose and readership. Participants go through Learning Foundations, Environment Setup and Hands-on in that order, and open Support when they get stuck. Design is the section to read after the hands-on, when you want to know the mechanisms in detail or when you extend a feature.

| Section | Purpose | What it contains | Main readers |
|---|---|---|---|
| Learning Foundations | Understand the basics of the technology | concepts of blockchain, Hardhat, SSI / DID / VC, and the study order | participants |
| Environment Setup | Prepare the exercise environment | installing the tools (Quickstart is done within Part 1 of the hands-on) | participants |
| Hands-on | Understand by running it | commands, expected output, things to check | participants |
| [Design](design/index.md) | Explain the mechanisms and the reasons behind the design | VCs, tokens, APIs, data flows, chosen approaches and reasons, open issues | people extending or implementing features, participants doing advanced study, instructors |
| [Support](operations/index.md) | Get unstuck during the exercises | troubleshooting, FAQ | participants and TAs |
| Workshop | Plan and run a course | Course Guide (plans by number of sessions, assessment), Facilitator Guide | instructors and TAs |
| About This Site | Edit the site, get in touch | building and editing the site, contact | site editors |

## System overview

```mermaid
flowchart TB
  subgraph DEV["Data sources"]
    HA["Home Assistant / sensors"]
    CAM["HUSKYLENS2 / USB camera"]
  end
  subgraph PUB["Publisher side (started with docker compose)"]
    MQ["mosquitto<br/>MQTT broker"]
    P["publisher :8080<br/>normalization, consent / VC checks, audit log"]
    BR["bridge<br/>reports purchases to the publisher"]
    AS["assistant :8090<br/>interprets and executes requests (Part 3)"]
  end
  subgraph MKT["Marketplace side (the 7 terminals in Quickstart)"]
    MO["mediator-owner<br/>registers data as merchandise"]
    HH["Hardhat :8545<br/>local chain"]
    ST["simple-storage<br/>stores the data itself"]
    IP["IPFS / PostgreSQL<br/>search metadata"]
    UI["iot-market-ui :5173<br/>merchandise list and purchase screen"]
    MB["mediator-buyer<br/>fetches and decrypts purchased data"]
  end
  subgraph USER["Users"]
    MM["MetaMask<br/>payment"]
    W["Phone wallet<br/>stores and presents VCs"]
  end
  HA -->|MQTT| MQ --> P
  CAM -->|event files| MO
  MO --> HH
  MO --> ST
  MO --> IP
  UI --> IP
  UI --- HH
  MM -->|purchase| UI
  ST --> MB
  HH -->|Purchase event| BR --> P
  P <-->|VC issuance and presentation| W
  P -->|ingested events| AS
```

Two groups of processes are started.

- **Marketplace side**: the blockchain (Hardhat), the merchandise UI, data storage, and the mediators. Start them in 7 terminals by following [Quickstart (run the stack)](setup/quickstart.md). Used for listing and purchasing data (the second half of Part 1 and the marketplace integration in Part 2).
- **Publisher side**: the MQTT broker and the publisher. Start them with `docker compose -f infra/docker-compose.yml up` in the course repository. Used for ingesting data, deciding whether sharing is allowed by consent or VC, and the audit log (the first half of Part 1, Part 2, and Part 3).

The two groups run independently. Note that the IPFS gateway on the marketplace side and the publisher both use port 8080, so they cannot run at the same time. Before a hands-on that uses the publisher, stop IPFS with `docker compose down` in the `ipfs` directory. In the Part 2 marketplace integration, the bridge reports purchase events to the publisher and connects them. The "Tech stack at a glance" table in [Hands-on](hands-on/index.md#tech-stack-at-a-glance) shows which hands-on uses which.

Small devices such as a Raspberry Pi with a camera can also serve as data sources.

![Raspberry Pi with a camera module](assets/raspberryPi.jpg){ width="360" }

## If You Want To Run One Demo First

If you want to check the basic Phase 1 / Phase 2 path without physical devices, start with `ha-demo-simulator` in §1.1 of hands-on Part 1. Phases 1–3 are the development stages of the platform, described in [Phase structure in the platform overview](platform-overview.md#phase-structure).

- Matching page: [Run the whole pipeline without hardware (HA Demo Simulator)](hands-on/ha-demo-simulator.md)
- What you can confirm:
  - `Home Assistant demo -> MQTT -> publisher`
  - state sharing for `temperature` and `power`
  - event sharing for `flood_risk_high` and `possible_littering`
  - `allowed`, `denied`, and the `audit log`

Start command:

```bash
cd ~/program/Blockchain_IoT_Marketplace
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile ha-demo up --build -d
```

Open:

- `http://localhost:8123`
- `http://localhost:8080/health`

??? note "Shortest Part 3 demo (not needed the first time)"
    `assistant-demo` is Part 3 (Intelligence Integration) content. If this is your first time, start from §1.1 above. If you want to see Part 3 first, `assistant-demo` starts the following in one command:

    - `assistant-demo`
    - `llm-mock`
    - `assistant-ui`

    Matching page: [Let an AI plan the steps (LLM Planner)](hands-on/llm-planner.md)

    Start command:

    ```bash
    cd ~/program/Blockchain_IoT_Marketplace
    docker compose -f infra/docker-compose.yml --profile assistant-demo up --build -d
    ```

    Open: `http://localhost:4173`

## Recommended Learning Order

The reading order is in the [Learning Roadmap (for beginners)](foundations/roadmap.md). After the foundations pages, do the hands-on part in this order.

1. [Prerequisites (install tools)](setup/prerequisites.md)
2. [Run the whole pipeline without hardware (HA Demo Simulator)](hands-on/ha-demo-simulator.md)
3. [Quickstart (run the stack)](setup/quickstart.md)
4. §1.2 of Part 1 in [Hands-on](hands-on/index.md) (one of the three pages)
5. §1.3 of Part 1 in [Hands-on](hands-on/index.md#13-trade-on-the-marketplace-v1-lane) (listing and purchase)
6. §1.4 (optional)

If you pick [Pull from Home Assistant (HA SSI Publisher)](hands-on/ha-ssi-publisher.md) in §1.2, do §1.2 right after §1.1 without running Quickstart, then run Quickstart and go on to §1.3. The publisher on that page uses port 8080, the same port as the Quickstart IPFS.

If you get stuck, see [Troubleshooting](operations/troubleshooting.md). Instructors and TAs should first read the [Course Guide](foundations/course-guide.md) to plan the course.

## Run docs locally

Run this in the folder where you cloned this site's repository (`ertlnagoya/iw3ip.github.io`). The example below assumes it is cloned to `~/program/iw3ip.github.io`. The course repository also has a `docs/` folder, but that holds separate, older documents.

```bash
cd ~/program/iw3ip.github.io
python3 -m venv .venv
source .venv/bin/activate
pip install -r docs/requirements.txt
mkdocs serve
```

Open: `http://127.0.0.1:8000`
