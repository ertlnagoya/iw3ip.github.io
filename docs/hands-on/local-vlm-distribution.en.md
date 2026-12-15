# Enrich camera data with a local VLM

Analyze frames from a laptop PC and a USB webcam with a local VLM (vision-language model) running on the PC, attach semantic text to them, and distribute that AI-enriched data over the IoT data-distribution platform. The images are not sent to an external cloud, and the analysis runs entirely on the PC.

> **What you'll do**: analyze a webcam image with a local VLM and distribute the generated semantic data (descriptions) over the platform
>
> **Prerequisites**: [Prerequisites (install tools)](../setup/prerequisites.md) completed, Docker and Python 3 available, and a USB webcam connected to the PC (the Quickstart stack is not used)
>
> **Keep running**: nothing needs to be running. §1 starts the publisher, mosquitto and the VLM (Ollama)
>
> **What you need**: laptop PC + USB webcam + Docker (including the VLM) + Python 3 (a venv with OpenCV)
>
> **Time required**: approx. 40–60 min (the first model pull takes a while)

!!! note "Where this page belongs"
    - This is 3.1 in Part 3 (intelligence integration) ([Hands-on](index.md#31-enrich-camera-data-with-a-local-vlm)).
    - Camera capture basics are covered in [Detect with a USB webcam (OpenCV)](webcam.md).
    - This page covers "camera → local VLM → distribute semantic data" as a single flow.
    - You can do this page on its own, once the prerequisites are done and you have Docker, Python (a venv with OpenCV) and a USB webcam. You do not need to have finished the Part 2 pages.
    - Per-tier projection with a VLM is covered in §12 of [Tier by semantic level (VLM and semantic representation / Stage T)](data-user-vc-tiered-semantic.md#12-semantic-level-redaction-vlm--face-blur) in Part 2. It uses the same `--profile vlm` VLM and the same `description_full` / `description_summary` as §12. You can do §12 and this page in either order.
    - Previous page: [Trace a VLM summary back to the image (C2PA / Stage P, P3)](c2pa-provenance-vlm.md)
    - Next page: [Protect camera images before handing them to AI (local vs cloud)](privacy-compare.md)

## Goal

Raw images are not distributed. You distribute the semantic derivatives a local VLM produces. You generate a detailed description (`description_full`) and a privacy-scrubbed summary (`description_summary`), and check a design that preserves privacy and data sovereignty by running the AI locally.

## What this page covers

- how to embed a local VLM (Ollama) into the platform and generate semantic data from an image
- the idea of distributing "semantic derivatives"
- separating a PII-bearing detailed description from a redacted summary
- that the model used and any degraded steps (`processing_warnings`) are auditable

## Overview

```mermaid
flowchart LR
  CAM["USB webcam<br>+ laptop"]
  PUB["publisher"]
  OL["vlm container<br>(Ollama: llava/moondream)<br>--profile vlm"]
  ING["distributed to<br>/platform/ingest"]
  CAM -->|"snapshot.jpg"| PUB
  PUB <-->|"/api/generate"| OL
  PUB -->|"description_full / summary"| ING
```

## Required environment { #prerequisites }

- Docker is available and you can run `docker compose -f infra/docker-compose.yml ...` at the top of the course repository
- If the IPFS from the [Quickstart (run the stack)](../setup/quickstart.md) is still running, stop it first (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`); IPFS and the publisher both use port 8080
- a USB webcam is recognized by the PC (trying [Detect with a USB webcam (OpenCV)](webcam.md) first makes this easier)
- A Python 3 virtual environment at the top of the course repository with OpenCV installed (`cd ~/program/Blockchain_IoT_Marketplace && python3 -m venv .venv && source .venv/bin/activate && pip install "opencv-python<5"`). In every new terminal, run `source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate`. With Homebrew Python and similar setups, `pip install` outside a venv fails
- Docker can use the `--profile vlm` profile (the first model pull downloads several GB)

## Shortest path

For a first pass, these four steps are enough. When you finish, delete the images you sent to the publisher as described in [Clean up](#clean-up).

1. start the services with `--profile vlm` and wait for the model pull
2. capture a single still image from the webcam
3. submit that image to the platform and let the local VLM analyze it
4. confirm with `/platform/ingest` that the distributed row carries the semantic data (`description_*`)

## 1. Start the services with the VLM

The VLM is opt-in. Adding `--profile vlm` also starts the Ollama service and `vlm-pull`, which pre-fetches the model. Run this at the top of the course repository (the example below assumes you cloned it under `~/program/`).

```bash
cd ~/program/Blockchain_IoT_Marketplace
export VLM_BACKEND=ollama
# For a CPU-only laptop, the lightweight moondream is recommended.
# Use llava, the default, if you want higher quality and have time.
export VLM_MODEL=moondream
# When the PC is busy, the first inference on CPU can exceed the default wait of 180 s, so raise it.
export VLM_TIMEOUT_SEC=600
export IMAGE_REDACTION_BACKEND=opencv
PLATFORM_INGEST_READ_ENABLED=true docker compose -f infra/docker-compose.yml --profile vlm up --build -d \
  publisher mosquitto vlm vlm-pull
```

Wait until `vlm-pull` finishes fetching the model (first time only, several GB).

```bash
docker compose -f infra/docker-compose.yml logs -f vlm-pull
# when the pull is complete, vlm-pull stops and the log output ends by itself
```

Confirm the publisher is up.

```bash
curl -s http://localhost:8080/health | jq .
```

Expected output:

```text
{
  "status": "ok",
  "service": "publisher"
}
```

Right after `up --build` the publisher may not be ready yet, and the command may print `curl: (56) Recv failure: Connection reset by peer` or nothing. In that case wait a few seconds and run it again.

!!! tip "Choosing a model"
    `llava` gives richer descriptions, while `moondream` is small (about 1.7 GB)
    and responds faster. On CPU only, the time depends heavily on the PC's load.
    On a Mac (Apple M3) with little else running, one image (two inferences: the
    full description and the summary) took about 50–80 s with llava and about
    15 s with moondream. When other work kept the PC busy, one llava inference
    took 3–8 minutes, and even moondream's first inference took over 180 s. Get the flow working with `moondream` first, then switch to
    `VLM_MODEL=llava` to compare quality. The wait time `VLM_TIMEOUT_SEC` defaults
    to 180 s; the command above sets it to 600 s. Raise it further for llava or if
    600 s is still not enough.

## 2. Capture one frame from the webcam

Grab a single still image from the USB webcam and save it as `snapshot.jpg`. Save the script below as `capture_snapshot.py` at the top of the course repository (`~/program/Blockchain_IoT_Marketplace`) and run it there. The script uses OpenCV, so activate the venv from "Required environment".

```python
# capture_snapshot.py
import cv2

cap = cv2.VideoCapture(0)          # if you have multiple cameras, try 1, 2, ...
ok, frame = cap.read()
cap.release()
if not ok:
    raise SystemExit("Could not capture from the camera (check index / usage)")
cv2.imwrite("snapshot.jpg", frame)
print("saved snapshot.jpg")
```

```bash
cd ~/program/Blockchain_IoT_Marketplace
source .venv/bin/activate
python3 capture_snapshot.py
```

!!! note "No camera / cannot open it"
    You can substitute any JPEG as `snapshot.jpg`. If capture fails due to camera
    index or usage, see the `mock` mode and troubleshooting in the
    [Detect with a USB webcam (OpenCV)](webcam.md).

## 3. Get the "meaning" from the publisher

POST the captured image to the publisher's `/semantic/analyze`. The analyzer inside the publisher analyzes it and returns only a structured Semantic Intermediate Representation (SIR) and never the raw pixels. No wallet or VC is required, so you can try it immediately. This analyzer is not the VLM. By default it is a stub that returns fixed values whatever the image; started with `SEMANTIC_ANALYZER_BACKEND=vision`, it analyzes the image with OpenCV. The VLM captions are added when you distribute in §4.

```bash
cd ~/program/Blockchain_IoT_Marketplace
curl -s -X POST http://localhost:8080/semantic/analyze \
  -F "file=@snapshot.jpg" \
  -F "source_device_id=laptop-webcam-01" \
  | jq '{scene_summary, people, sensitive_regions: [.sensitive_regions[].type], events: [.events[].type], privacy_risk_score, analyzer_version}'
```

With the default stub, the following fixed values come back regardless of the image. If you start with `SEMANTIC_ANALYZER_BACKEND=vision`, the values change with the image.

```json
{
  "scene_summary": "研究室の入口付近に1人の人物がいる（mock出力）",
  "people": {"count": 1, "identities": []},
  "sensitive_regions": ["face", "text", "unknown_sensitive"],
  "events": ["person_detected"],
  "privacy_risk_score": 0.78,
  "analyzer_version": "mock-semantic-analyzer/v1"
}
```

!!! note "Choosing the analyzer"
    The default is a deterministic stub. For real OpenCV face detection, set
    `SEMANTIC_ANALYZER_BACKEND=vision` when starting the publisher. If you started
    with `VLM_BACKEND` set as in §1, the distribution step below also attaches VLM descriptions
    (`description_*`).

## 4. Distribute the semantic data over the platform

Submit the image to the publisher and publish an event that points at it, so the AI-derived data enters the distribution pipeline. Running the answer program of the next section (`answer_program.py`) with `--distribute` does consent registration → `/media/upload` → `/simulate/publish` in one go. Run it with the `snapshot.jpg` taken in §2 before the checks in §5.

```bash
cd ~/program/Blockchain_IoT_Marketplace
source .venv/bin/activate
python3 examples/hands_on/local_vlm_distribution/answer_program.py \
  --base-url http://localhost:8080 --image snapshot.jpg --distribute
```


If you started with `VLM_BACKEND` set as in §1, the publisher also calls the VLM here and attaches `description_full` / `description_summary` / `description_model` / `description_generated_at` to the row. Only when the VLM or the face blur fails is `processing_warnings` (such as `vlm_unavailable`) attached as well.

!!! info "Consumer-side retrieval is tier-gated"
    To read the attached `description_*` on the consumer side you need a
    ViewerToken, obtained by presenting the PurchaseViewerVC issued by `/marketplace/claim`.
    The `data_user_attrs` passed to the claim decide its tier (see §3 of
    [Tier the response by trust (DataUserVC / Stage T)](data-user-vc-tiered.md#3-three-marketplaceclaim-calls)) (`/platform/data` returns 401
    for a plain GET). Projecting `description_full` / `description_summary` per
    trust tier is covered in §12 of [Tier by semantic level (VLM and semantic representation / Stage T)](data-user-vc-tiered-semantic.md#12-semantic-level-redaction-vlm--face-blur).
    This page covers "camera → local model semantic enrichment →
    distribute over the platform".

## 5. What to check

- `/semantic/analyze` returns structured semantic data (SIR) only, never the raw image
- the meaning is produced on the PC only, without sending images to a cloud (the next item, `description_*`, shows that the local VLM ran)
- when `VLM_BACKEND` is set, the distributed row carries `description_*` (descriptions and model ID). Because §1 started with `PLATFORM_INGEST_READ_ENABLED=true`, you can check the last distributed row with the command below (seeing the content without a ViewerToken works only with this check-only setting)

    ```bash
    curl -s http://localhost:8080/platform/ingest | jq '.[-1] | {description_full, description_summary, description_model, processing_warnings}'
    ```

## Something to think about

- When you distribute "semantic derivatives" instead of the raw image, what changes from the standpoint of privacy and data sovereignty?
- List the benefits and limits (speed, accuracy, operations) of running locally instead of using a cloud API.

## Work through the exercise

Exercise programs are provided so first-time students can progress step by step: read the overall structure (Step A), fill in the template (Step B), then add a feature from scratch (Step C).

Exercise programs:

- [Problem program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/local_vlm_distribution/problem_program.py) (with TODOs)
- [Answer program](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/local_vlm_distribution/answer_program.py)
- [Exercise guide (with a structure walkthrough)](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/local_vlm_distribution/README.md)

### Step A. Read the structure and the program

From the README "Big picture", grasp the three functions: `analyze_frame()` (POST to `/semantic/analyze` to get the SIR), `summarize_sir()` (one-line summary of the SIR), and `distribute_frame()` (register consent → upload → publish). This shows the flow in which the image stays on the PC and only the meaning goes out.

### Step B. Fill in the two TODOs (task)

Implement the two TODOs in `problem_program.py`.

- **TODO 1 `summarize_sir()`**: read people count, object/sensitive-region counts, and the scene summary from the SIR and return a one-line summary
- **TODO 2 `build_event()`**: build the event payload that carries the uploaded image (`image_url`) into the platform

```bash
cd ~/program/Blockchain_IoT_Marketplace
source .venv/bin/activate
python3 examples/hands_on/local_vlm_distribution/problem_program.py \
  --base-url http://localhost:8080 --image snapshot.jpg
```

If you run it before implementing the TODOs, it ends with `NotImplementedError: TODO 1: implement summarize_sir()`. This is expected, because the TODOs are not implemented yet. The message goes away once you implement them.

Compare with `answer_program.py`. Add `--distribute` to run the distribution too.

!!! note "If `--distribute` times out"
    `/simulate/publish` responds only after VLM inference finishes. On a CPU-only PC inference takes tens of seconds to minutes, so the program may exceed its wait time and stop with an error such as `TimeoutError` (the wait defaults to 600 s and can be changed with the `HANDS_ON_HTTP_TIMEOUT` environment variable; an older course repository uses 10 s, so run `git pull`). The publisher keeps processing, and the row is recorded once inference is done. Confirm that a row with `raw_topic` `homeassistant/event/possible_littering` and `action` `allow` was added (checking via `/platform/data` needs a ViewerToken):

    ```bash
    curl -s localhost:8080/audit/logs \
      | jq '[.[] | select(.raw_topic == "homeassistant/event/possible_littering")][0] | {ts, action, reason}'
    ```

### Step C. Add a feature from scratch (advanced)

Without a template, implement one of these yourself:

- **Richer summary**: list each `sensitive_regions[].type` and warn when `privacy_risk_score` is high
- **Frame sampling**: capture N frames on a timer and distribute only the one with the highest privacy risk
- **New derived field**: add a value computed from the SIR (e.g. `people_count`) to the event `data`
- **Custom analyzer**: implement a new `SemanticAnalyzer` in `publisher/app/semantic_analyzer.py` and switch to it with `SEMANTIC_ANALYZER_BACKEND`

## Going further (extension directions)

- **Natural-language search and processing**: collect the accumulated captions (`description_full`) into a record with observation IDs and times, and search it in natural language with an LLM ([Search stored VLM captions in natural language](vlm-caption-search.md)). Breaking a request into a plan is covered in [Run the regional safety assistant](regional-safety-assistant.md) and [Let an AI plan the steps (LLM Planner)](llm-planner.md) (both use a prepared event file, not VLM captions).
- **Remote device control**: based on the analysis result, separate `plan` and `execute` to operate a device (same Part 3).
- **Raspberry Pi + Pi camera**: split the roles so the Pi captures and the PC/host runs inference (this page keeps everything on the laptop first).

## Common issues

- the first model pull is large and slow → wait for completion in the `vlm-pull` logs; do it when you have bandwidth to spare
- inference is slow / times out on CPU (`processing_warnings` shows `vlm_unavailable` and `description_*` is `null`) → use the lightweight `VLM_MODEL=moondream`, or raise `VLM_TIMEOUT_SEC` (default 180 s; for example `export VLM_TIMEOUT_SEC=600`, then restart with the §1 command). Restarting the publisher clears the `/platform/ingest` rows kept in memory, and `media_cleanup.py` can no longer find the blurred copies of the images sent before. Run `media_cleanup.py` from [Clean up](#clean-up) before restarting
- `processing_warnings` shows `vlm_unavailable` → check that the `vlm` service is up and the model pull is complete (`docker compose -f infra/docker-compose.yml --profile vlm ps` / `docker compose -f infra/docker-compose.yml logs vlm-pull`)
- `vlm_unavailable` appears even though the model is running → look at `docker compose -f infra/docker-compose.yml logs publisher | grep "vlm describe failed"`. If it says `empty/invalid response`, the model returned an empty string. With moondream, the summary of images with a person in them sometimes came back empty. Update the source code repository to the latest `main` and rebuild the publisher with the §1 command (with `--build`). The summary prompt for moondream has been changed to a short sentence that does not come back empty. If it is still empty, try `VLM_MODEL=llava`.
- the camera cannot be opened → change the camera index, stop the process holding it, or on macOS allow camera access for your terminal app (see [Detect with a USB webcam (OpenCV)](webcam.md))
- `media_cleanup.py` stops with `could not delete from iw3ip-publisher` → the publisher is stopped. Start it with `docker compose -f infra/docker-compose.yml --profile vlm up -d publisher` and run it again
- `media_cleanup.py` warns `could not read /platform/ingest` → the publisher was started without `PLATFORM_INGEST_READ_ENABLED=true`. The images you sent are deleted, but the blurred copies are not found

## Clean up

The `snapshot.jpg` you sent to `/media/upload` in §4 is stored in the publisher's data volume (`infra_publisher_data`). Because the publisher runs with `IMAGE_REDACTION_BACKEND=opencv`, it also stores a face-blurred copy (`image_url_redacted`) under another name. `docker compose ... down` keeps the volume, so the images stay after the publisher stops. Delete these files before stopping the publisher. The volume also holds the issuer key and the consent records used by other pages, so do not delete the whole volume.

At the top of the course repository, run the following with the image you sent in §4 (if you gave `problem_program.py` a different image in Step B, list that image too).

```bash
cd ~/program/Blockchain_IoT_Marketplace
python3 examples/hands_on/media_cleanup.py snapshot.jpg
```

```
[cleanup] deleted 2 files from iw3ip-publisher (2 media names checked)
```

`media_cleanup.py` collects the names of the files to delete from the SHA-256 of the images (the name the publisher stores them under) and from the rows of the publisher's `/platform/ingest`. The number depends on how many images you sent. The blurred copies can be found only through the `/platform/ingest` rows. The rows are kept only in the publisher's memory and are lost when the publisher stops or is restarted with other settings, so run this first.

If you took `snapshot.jpg` again and no longer have the images you sent before, add `--all-ingested`. It deletes every image in the rows the publisher has received since it started, blurred copies included.

```bash
python3 examples/hands_on/media_cleanup.py --all-ingested
```

Then delete the local image.

```bash
rm -f snapshot.jpg
```

If you stop here, stop the publisher and the VLM with `docker compose -f infra/docker-compose.yml --profile vlm down`. If you go on to the next page, leave them running.

## Next steps

Next is [Protect camera images before handing them to AI (local vs cloud)](privacy-compare.md). You hand the same camera image to AI in four ways and compare what leaves the PC.

- First delete the images you sent to the publisher as described in [Clean up](#clean-up). When §1 of the next page restarts the publisher with different settings, the rows needed to find the blurred copies are lost. You can leave the publisher and the `vlm` container running.
- The next page starts Ollama in a separate container (`iw3ip-ollama`, port 11434). The `vlm` container does not publish a port to the host, so they do not clash.
- The next page also uses the virtual environment (`.venv`) and OpenCV made on this page.

## Related pages

- Helpful to try first: [Detect with a USB webcam (OpenCV)](webcam.md)
- Details: DataUserVC × tiered access ([§8 media integration](data-user-vc-tiered-media.md#8-real-data-integration-option-b--http-media-gateway), [§12 VLM tier](data-user-vc-tiered-semantic.md#12-semantic-level-redaction-vlm--face-blur)) / [Let an AI plan the steps (LLM Planner)](llm-planner.md)
- Design: [Tiered access design spec](data-user-vc-tiered-spec.md)
