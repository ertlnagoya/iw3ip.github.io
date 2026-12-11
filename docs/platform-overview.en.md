# Platform Overview

This page explains what kind of project IW3IP is.  
It first sets out the social background and the problems, and then shows the technical approach IW3IP takes to them.

## Overview Figure

```mermaid
flowchart LR
  A["Current society\nIoT devices generate large amounts of data"] --> B["Existing problems\nOpaque data flows\nDifficult fine-grained consent\nHard to balance privacy and public benefit\nCentralized municipal systems are costly"]
  B --> C["IW3IP\nPolicy Check\nSSI / DID / VC\nBlockchain / Smart Contract\nAudit Log"]
  C --> D["Adjustable sharing granularity\nRaw data / summary / events"]
  C --> E["Machine-readable conditions\npurpose / duration / reshare rules"]
  C --> F["Expected outcomes\nuser-led control\nauditability\nstep-by-step sustainable operation"]
```

IW3IP aims to redesign data sharing around **granularity control, consent conditions, and auditability** together.

## What is happening in society today

Many network-connected IoT devices are already part of daily life: smartwatches, home monitoring cameras, household energy devices, and sensors in factories and vehicles.

These devices generate many kinds of data, such as temperature, location, images, operation history, and anomaly detection results. The data is used to provide services, predict failures, and train AI models.

## How existing systems usually work

In many current services, a user buys a device, the device sends data to the cloud, the provider stores and analyzes it, and the user receives the results through an app.

This is convenient, but the data flow is concentrated on the provider side.

## Where the problems are

### 1. Users cannot easily see how their data flows

Users find it hard to know **which data** is used, **by whom**, and **for what purpose**.  
Even when the consent conditions are written in the terms of service, few users understand them in detail.

### 2. Users cannot define fine-grained usage conditions

Users want different things. One may say "temperature data may be shared for research", another "I do not want to hand over the video as is", and another "it may be used for AI training, but not redistributed".

Most existing systems give users no way to specify such detailed conditions and have the system enforce them.

### 3. It is hard to verify afterwards

If the usage history and contract conditions stay inside one provider's database, a third party has no way to check whether the data was really used under those conditions.

### 4. It is hard to use socially important information while protecting privacy

Data sharing is needed in situations of high public value, such as providing clues about crimes, finding lost items, searching for missing persons, and tracking littering or risky behavior in a neighborhood.

However, sharing continuous video or raw data that can identify individuals widely is not desirable. What is needed is **a mechanism that protects privacy and provides only the necessary information when it is needed**.

Today, things tend to lean one way or the other: information is not shared because privacy comes first, or too much information is collected because solving the problem comes first. IW3IP works on achieving both.

### 5. Sustainability of municipality-wide deployment

Municipalities have deployed security cameras and community monitoring systems in bulk, but the initial, communication, and maintenance costs are large, and renewal requires another large investment. Depending on budgets or subsidies makes long-term operation difficult. Also, although each area needs a different granularity and operating policy, the designs tend to be uniform.

Installing many cameras is not enough to make a system last. The design should allow low-cost, step-by-step deployment and let communities and users share the roles in keeping it running.

## The research question

IW3IP works on the following question.

**Can we keep the convenience of IoT data while letting users hold control over their data and devices?**

Besides protecting data, IW3IP builds a mechanism that controls, based on the user's intent, who can use the data, under which conditions, for how long, and for what purpose.

## What IW3IP aims to provide

IW3IP (IoTxWeb3 Intelligence Platform) is a platform that integrates IoT, Web3, and intelligent processing.

The basic policy is to **move sovereignty over IoT devices and data to the user side**. To do this, IW3IP combines the following elements.

- Blockchain
  - handles usage conditions and verification information in a traceable form
- Smart contracts
  - automate processing that follows the conditions
- SSI (Self-Sovereign Identity)
  - handles the relations among users, devices, and services without relying only on centralized authentication
- DID / VC
  - make it easier to decide by machine who has which permission and which consent conditions apply

IW3IP **does not assume that raw data is always collected**.  
The design lets you adjust the granularity of what is shared to suit the purpose.

- share raw data
- share only features or summaries
- share only detected events

For example, in crime prevention and community monitoring, instead of sharing continuously recorded video as is, sharing only events such as

- `person_detected`
- `possible_littering`
- `suspicious_activity`
- `lost_item_detected`

with minimal metadata (time, place, confidence) achieves both privacy and usefulness.

Also, instead of a municipality or a large operator carrying everything, IW3IP lets people combine existing devices in homes and shops, small sensors in the community, and modules for each use case, and **add only the functions they need, step by step**.

## What changes with IW3IP

The figure shows the difference between the conventional model and the IW3IP model.

```mermaid
flowchart TD
  A["Existing model: device -> provider cloud -> provider decides usage"] --> B["User has limited visibility and weak control"]
  C["IW3IP model: device -> policy check -> shared platform"] --> D["User conditions become explicit, verifiable, and enforceable"]
```

IW3IP inserts a layer that checks "may this data be sent?" before the data is sent. The user's consent conditions and purpose restrictions are expressed in a machine-readable form and decided automatically.

This design responds to needs such as the following.

- "I do not want to show the video itself, but I do want to share that something abnormal happened."
- "Research use is fine, but I do not want it used for advertising."
- "I want to help with local safety, but I do not want constant surveillance."
- "I want to use existing devices instead of relying only on large municipal installations."

## What the samples on this site demonstrate

The samples on this site let you check the following flow.

1. Receive data from Home Assistant or sensors.
2. Normalize the data into a common schema.
3. Decide `allow` or `deny` based on a Consent VC (a verifiable credential that expresses consent conditions; see [SSI / DID / VC Basics](foundations/ssi-did-vc-basics.md)).
4. Record an audit log.

The figure below shows how this flow splits into `allow` and `deny`.

```mermaid
flowchart LR
  SRC["Home Assistant<br>or sensors"] --> NORM["Normalize into<br>a common schema"] --> CHK{"Does it meet the<br>Consent VC conditions?"}
  CHK -->|"allow"| SEND["Send to the shared platform"]
  CHK -->|"deny"| STOP["Do not send"]
  SEND --> AUD["Audit log"]
  STOP --> AUD
  classDef allow fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
  classDef deny fill:#fde2e2,stroke:#c0392b,color:#7b241c
  class SEND allow
  class STOP deny
```

Even when the data is not sent, the decision is recorded in the audit log. This is the minimum foundation: check whether data may be sent before sending it, and record the result.

## Phase structure

IW3IP is designed to be extended in stages.

### Phase 1: Data Exchange

- data sharing
- decisions based on consent conditions
- audit logging

### Phase 2: Event / Intelligence Sharing

- handles detection results and event sharing, not only raw data
- examples: `person_detected`, `possible_littering`

### Phase 3: Decision / Control Integration

- AI-based decisions
- control commands
- strict access control through a PEP (Policy Enforcement Point)

In Phase 3, besides sharing events, the aim is to **interpret a human request and connect it to checking events and operating devices**.

For example, the Phase 3 sample on this site handles a request such as:

> If littering or risky behavior is increasing on the north side of the park, tell me. If needed, turn on the lights and notify the manager.

The system breaks this down as follows.

1. Read the target area and the events to watch from the request.
2. Evaluate the counts of events such as `possible_littering`.
3. Run `light_on` or `send_notification` when the condition holds.

#### Phase 3 Role Diagram

```mermaid
flowchart LR
  A["Human request\nExample: respond if anomalies increase in park north"] --> B["Planner\nconvert request into a structured plan"]
  B --> C["Event Collector / Evaluator\ngather relevant events and check conditions"]
  C --> D["Actuator\nissue commands such as lighting and notification"]
  C --> E["Audit / Execution Log\nrecord request, plan, evaluation, and result"]
  D --> E
```

Phase 3 does not put the AI processing into one component. It **separates request interpretation, evaluation, control, and auditing**. This lets you, for example, replace only the planner with an LLM, or make only the evaluator a strict rule engine.

## The questions IW3IP tries to answer

IW3IP tries to answer three questions:

- Can people decide for themselves how their data is used?
- Can the system enforce those conditions automatically?
- Can we verify afterwards whether the rules were followed?

Blockchain, Hardhat, SSI, DID, and VC are each independent technologies, but IW3IP combines them as **components of a single data-sharing platform**.

## Background in public information

The problems discussed here are based on the following public information.

- In 2024 (Reiwa 6), 82,563 missing-person reports were received [1].
- Online procedures for reporting and searching for lost property are in place [2], [3], which shows that losing and finding things is an everyday problem.
- Cameras with facial recognition are effective for crime prevention but also carry a risk of privacy violation [4]. Research has also discussed installing security cameras in harmony with privacy [5].
- In municipal security camera deployments, installation cost, operating cost, and public acceptance are ongoing issues [6].

In practice, three things exist at once: the need to share information, the need to respect privacy, and the cost of maintenance. IW3IP aims to be a platform that deals with all three together.

## Examples of social problems that fit IW3IP

IW3IP is not limited to crime prevention and community monitoring. It suits any situation where people want to share necessary information but want to avoid sharing raw data all the time.

| Social problem | Information worth sharing | Sharing to avoid | Why IW3IP fits well |
|---|---|---|---|
| Disaster-time community information sharing | flooding, fallen trees, blocked roads, places needing evacuation support | detailed video of private homes, continuous location tracking | Data can be shared per event, and purpose-limited sharing only in emergencies is easy to set up |
| Elderly care and monitoring | falls, unusually long inactivity, abnormal behavior patterns | continuous indoor video, full-life surveillance | "Share only when abnormal" is easy to design and fits with respecting privacy |
| School routes and neighborhood safety | risky behavior, suspicious movement, signs of accidents | continuous tracking of children or residents | It is easy to share only the events needed for local safety |
| Infrastructure maintenance | cracks, failure signs, unusual vibration, abnormal temperature | complete inspection video or full equipment data | It suits sharing centered on summaries and anomaly events instead of raw data |
| Shopping streets and local revitalization | crowd level, changes in pedestrian flow, stay patterns, event-time activity | person-level behavioral history or tracking | It is easy to use for explaining the sharing of aggregate values and anonymized events |

## Non-camera use cases

IW3IP is not a platform only for camera video. Controlling sharing conditions and turning data into events work just as well for non-camera data such as temperature, vibration, power, human presence, and location.

| Use case | Example input data | Role of AI / analysis | Examples of shareable events |
|---|---|---|---|
| Environment and disaster response | temperature, humidity, CO2, rainfall, water level, vibration | anomaly detection, flood-risk estimation, evacuation support | `high_co2`, `flood_risk_high`, `abnormal_vibration` |
| Elderly care and daily-life monitoring | human presence, door open/close, power consumption, room temperature | daily-routine deviation detection, long inactivity detection, fall estimation support | `no_activity_long`, `possible_fall`, `daily_pattern_changed` |
| Community infrastructure maintenance | vibration, strain, temperature, current | deterioration-sign detection, predictive maintenance, anomaly classification | `bridge_vibration_anomaly`, `equipment_overheat`, `maintenance_recommended` |
| Energy optimization | power consumption, generation, battery level | demand forecasting, peak control, abnormal usage detection | `peak_warning`, `battery_low`, `abnormal_power_use` |
| Agriculture and environmental control | soil moisture, light level, air temperature, humidity | irrigation timing estimation, disease-risk estimation, growth-state analysis | `watering_needed`, `disease_risk_high`, `growth_delay` |
| Mobility and logistics | GPS, acceleration, cargo-space temperature, open/close history | delay prediction, unsafe-driving detection, temperature-excursion detection | `delivery_delay_risk`, `unsafe_driving`, `temperature_excursion` |
| Commercial facilities and building management | human presence, CO2, light level, HVAC status, power use | crowd estimation, HVAC optimization, failure prediction | `crowded_area`, `hvac_fault_risk`, `energy_waste_detected` |
| Healthcare-adjacent monitoring | heart rate, activity level, sleep, room temperature | health-change detection, monitoring alerts, abnormal-trend classification | `health_risk_change`, `sleep_pattern_abnormal`, `urgent_check_recommended` |

In every one of these use cases, there is no need to share all the raw data. It is enough to share analysis results, anomaly events, and summary values for a limited purpose. IW3IP's **Consent VC-based conditions**, **audit logging**, **event sharing** (Part 2), and **AI-based decisions** (Part 3) meet this requirement.

## What to read next

The reading order is in the [Learning Roadmap (for beginners)](foundations/roadmap.md). To get started, go in this order.

1. Technical foundations: start with [Blockchain Basics](foundations/blockchain-basics.md)
2. Install the tools: [Prerequisites (install tools)](setup/prerequisites.md)
3. Run it first: [Run the whole pipeline without hardware (HA Demo Simulator)](hands-on/ha-demo-simulator.md)

For the research background, read [Publications](publications.md) and [References and Further Learning Materials](foundations/references.md).

## References

[1] National Police Agency of Japan, 「令和6年における行方不明者届受理等の状況」 [Status of missing person reports in 2024] (in Japanese), 2025, <https://www.npa.go.jp/publications/statistics/safetylife/R6_yukuefumeishakouhoushiryou2.pdf>

[2] National Police Agency of Japan, 「オンラインでの申請等の案内」 [Guidance for online applications] (in Japanese), <https://www.npa.go.jp/policies/application/shinseisys/>

[3] National Police Agency of Japan, 「落とし物の届出・検索」 [Lost property report and search] (in Japanese), <https://www.npa.go.jp/bureau/soumu/ishitsubutsu/ishitsu-todokedekensaku.html>

[4] Personal Information Protection Commission, Japan, 「顔識別機能付き防犯カメラの利用に関する法的整理と検討課題」 [Legal issues on the use of security cameras with facial recognition] (in Japanese), 2022, <https://www.ppc.go.jp/files/pdf/20220128_shiryou-2_kentoukadai.pdf>

[5] N. Chiba and K. Hino, "CCTV installation in public areas balancing privacy and security: Analysis of the issues, case law, and newspaper articles" (in Japanese), Reports of the City Planning Institute of Japan, vol. 16, no. 2, pp. 124–128, 2017. DOI: [10.11361/reportscpij.16.2_124](https://doi.org/10.11361/reportscpij.16.2_124)

[6] H. Muranaka, M. Amemiya, and T. Ohyama, "Survey and evaluation of large-scale installation of CCTV in public space by local governments" (in Japanese), Journal of the City Planning Institute of Japan, vol. 51, no. 3, pp. 357–364, 2016. DOI: [10.11361/journalcpij.51.357](https://doi.org/10.11361/journalcpij.51.357)
