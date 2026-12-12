# Protect camera images before handing them to AI (local vs cloud)

Hand the same webcam frame to AI in four ways, and each time compare **what left the PC** and **what the AI's description reveals**. The cloud AI is replaced by a mock server that records everything it receives, so no API key is needed and no data leaves the PC.

> **What you'll do**: Hand the same image to AI in four configurations and compare what left the PC and what the descriptions say
>
> **Prerequisites**: Having run [Enrich camera data with a local VLM](local-vlm-distribution.md) once helps
>
> **Keep running**: nothing needs to be running. §1 starts the publisher, the local VLM (Ollama) and the mock cloud AI
>
> **What you need**: PC + USB webcam (or a JPEG image) + Docker + Python 3
>
> **Time required**: approx. 90–120 min (the first run takes longer because the VLM model has to be downloaded)

!!! note "Where this page belongs"
    - This is 3.2 in Part 3 ([Hands-on](index.md#32-protect-camera-images-before-handing-them-to-ai)).
    - Previous page: [Enrich camera data with a local VLM](local-vlm-distribution.md)
    - Next page: [Search stored VLM captions in natural language](vlm-caption-search.md)

## Goal

When analyzing camera images with AI, sending the raw image to the cloud gives the best accuracy, but the faces, clothing, and text in the background all leave the PC. Processing on the PC keeps everything inside, but the available models are smaller and slower. This exercise runs four configurations, including the options in between (hide before sending, send text only), so that you can measure the trade-off between privacy and usefulness yourself.

## What this page covers

- What leaves the PC as-is when an image is sent to a cloud AI
- Clues that still leave the PC even after faces are blurred on the PC
- How to turn the image into semantic data (people count, region types) on the PC and send only text, and the limits of that approach
- How far data should be processed before it is shared on IW3IP

## The four configurations

```mermaid
flowchart LR
  F["Webcam frame"] --> A["A. as-is"] -->|image| CV["Cloud VLM<br/>(mock server)"]
  F --> B["B. Local VLM<br/>(Ollama)"]
  F --> C1["C. Blur faces<br/>on the PC"] -->|blurred image| CV
  F --> D1["D. Turn into semantic<br/>data on the PC"] -->|text only| CL["Cloud LLM<br/>(mock server)"]
```

| Configuration | What leaves the PC | What to check |
|---|---|---|
| A. Send the raw image to a cloud VLM | the image itself | Baseline: everything visible leaves |
| B. Process with a local VLM | nothing | How description quality and speed change |
| C. Blur faces on the PC, then send to a cloud VLM | the blurred image | Whether clues other than faces (clothing, name tags, text in the background) remain |
| D. Turn into semantic data on the PC, send only text to a cloud LLM | text with the people count and region types | How useful a judgment can be without sending any image |

!!! warning "When taking pictures"
    Only photograph people who agreed to it (yourself, or a printed synthetic face). Do not point the camera at other people, ID cards, or screens showing personal data. All data in this exercise stays on the PC, but delete it afterwards as described in [Clean up](#7-clean-up).

## Required environment { #prerequisites }

- Docker
- If the IPFS from the [Quickstart (run the stack)](../setup/quickstart.md) is still running, stop it first (`cd ~/program/Blockchain_IoT_Marketplace/ipfs && docker compose down`); IPFS and the publisher both use port 8080
- Python 3 with OpenCV, installed in a venv at the top of the course repository (`cd ~/program/Blockchain_IoT_Marketplace && python3 -m venv .venv && source .venv/bin/activate && pip install "opencv-python<5"`; faces are found with OpenCV's YuNet detector, whose model ships in `publisher/models/` of the course repository). In the terminal that runs `answer_program.py` / `problem_program.py`, run `source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate` first
- An up-to-date course repository (`git pull`)
- A USB webcam (without one, pass a JPEG image with `--image`)

Matching files (`examples/hands_on/privacy_compare/` in the course repository):

- [mock_cloud_server.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/mock_cloud_server.py) — the mock cloud AI; saves what it receives under `received/`
- [answer_program.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/answer_program.py) — reference program that runs the four configurations
- [problem_program.py](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/problem_program.py) — exercise version with two parts to write yourself
- [README.md](https://github.com/ertlnagoya/Blockchain_IoT_Marketplace/blob/main/examples/hands_on/privacy_compare/README.md) — description of the exercise

## 1. Setup

Run from the top of the course repository. Use three terminals.

**Terminal 1: the publisher** (used for the semantic analysis in configuration D). With `SEMANTIC_ANALYZER_BACKEND=vision`, OpenCV detects faces and text-like regions.

```bash
cd ~/program/Blockchain_IoT_Marketplace
SEMANTIC_ANALYZER_BACKEND=vision docker compose -f infra/docker-compose.yml up --build -d publisher
curl http://localhost:8080/health
```

Right after `up --build` the publisher may not be ready yet, and the command may print `curl: (56) Recv failure: Connection reset by peer` or nothing. In that case wait a few seconds and run it again.

Start the **local VLM (Ollama)** and download the lightweight vision-language model `moondream` (about 1.7 GB).

```bash
docker run -d --name iw3ip-ollama -p 11434:11434 -v iw3ip_ollama:/root/.ollama ollama/ollama
docker exec iw3ip-ollama ollama pull moondream
```

If it prints `Conflict. The container name "/iw3ip-ollama" is already in use`, a container started earlier (for example in [Search stored VLM captions in natural language](vlm-caption-search.md)) is still there. Start it with `docker start iw3ip-ollama` instead of `docker run`, then run `ollama pull`.

The `vlm` service in docker-compose.yml does not publish port 11434 to the host, so Ollama runs as a separate container that programs on the PC can reach. If the Ollama desktop app or something else already uses port 11434, it cannot start, so quit it first (see [Troubleshooting](../operations/troubleshooting.md), 10).

**Terminal 2: the mock cloud AI**. With `--ollama-url`, it forwards each request to the local Ollama and returns a realistic description.

```bash
cd ~/program/Blockchain_IoT_Marketplace/examples/hands_on/privacy_compare
python3 mock_cloud_server.py --port 18080 --ollama-url http://localhost:11434 --ollama-model moondream
```

```
[cloud] mock cloud AI on http://127.0.0.1:18080 (forwarding to http://localhost:11434 (moondream))
[cloud] received data is saved under .../privacy_compare/received
```

## 2. Hand the frame to AI in four configurations

Run the comparison in **terminal 3**. It takes one frame from the webcam and hands it to AI in the four configurations in turn. Without a camera, add `--image picture.jpg`.

```bash
cd ~/program/Blockchain_IoT_Marketplace/examples/hands_on/privacy_compare
source ~/program/Blockchain_IoT_Marketplace/.venv/bin/activate
python3 answer_program.py --out-dir results
```

One example result with one synthetic face image (a StyleGAN2 face as a JPEG, passed with `--image`). It ran on an Apple M3 Mac with 24 GB of memory, with Ollama on the CPU only under Docker Desktop (8 CPUs and about 8 GB of memory given to Docker), and took about 2 minutes for all four. The time for A, the first one, includes loading moondream into memory. Run again right after, all four took under 20 seconds each. Times vary widely with the PC and its load; on a CPU-only PC one configuration can take several minutes or more.

| Configuration | What left the PC | Image sent (bytes) | Text sent (chars) | Time (s) | AI description (start) |
|---|---|---|---|---|---|
| A raw image -> cloud VLM | image and text | 49467 | 30 | 68.2 | The image shows a man with a beard and glasses, wearing a gray sweater. ... |
| B raw image -> local VLM | nothing | 0 | 0 | 6.3 | The image shows a man with a beard and glasses, wearing a gray sweater. ... |
| C faces blurred (1) -> cloud VLM | blurred image and text | 29791 | 30 | 31.5 | The image shows a close-up of a person's face, with the head and shoulders blurred out, ... |
| D meaning (text only) -> cloud LLM | text only | 0 | 325 | 14.8 | The image is a privacy-preserving summary of one camera frame. There is one person in the image, ... |

The results are saved under `results/`.

- `results/report.md` — the table above (the table here is reformatted; in `report.md` the column headers are `config`, `left the PC`, and so on, and the `left the PC` values are `image + text`, `nothing`, and `text only`)
- `results/outbound.jsonl` — for each request, what was sent and the AI's answer
- `results/frame.jpg` / `results/frame_blurred.jpg` — the frame and the copy with faces blurred

In this example both the mock cloud and the local path answer with the same `moondream`, so A and B give the same description. A real cloud VLM is a much larger model and describes in more detail. Times vary a lot with the PC.

## 3. Check what the cloud received

The mock cloud terminal prints one line per request.

```
[cloud] #001 A: image 49467 bytes, text 30 chars -> saved to received/
[cloud] #002 C: image 29791 bytes, text 30 chars -> saved to received/
[cloud] #003 D: image 0 bytes, text 325 chars -> saved to received/
```

If files from an earlier run are still in `received/`, the numbers continue from there (for example from `#004`). Adjust the file names below to those numbers.

What it received is saved as-is under `received/`. With a real cloud service, this would be handed to the provider's servers.

- `001_image1.jpg` (configuration A): the frame itself
- `002_image1.jpg` (configuration C): the face is blurred, but hair, clothing, and background remain. Small text in a corner of the image also remains
- `003.json` (configuration D): no image, only text. `003.json` is a record of the request (`id`, `received_at`, `tag`, `text`, and so on), and `text` holds the instruction to the AI followed by this JSON

```json
{"people_count": 1, "objects": ["person"], "sensitive_region_types": ["face", "unknown_sensitive"], "privacy_risk_score": 0.9}
```

The answer to D includes things the received JSON does not say, such as "the person is not wearing any clothing" and that there is no text. It received only the number of people, the object types, the types of sensitive regions and `privacy_risk_score`, which say nothing about clothing or text. Sending text only lets the least data leave the PC, but it also gives the AI less to judge from, and the AI may add made-up details about what it did not receive.

The answer to C also calls the image "black and white", although the image sent is in colour. Do not take a small VLM's description on trust; compare it with the images in `results/`.

## 4. Exercise: complete the exercise program

`problem_program.py` has two `TODO`s.

- **TODO 1 `redact_faces()`**: blur each detected face region. Use `cv2.GaussianBlur`, and widen the region a little so the hair line and chin are covered too
- **TODO 2 `sir_to_text()`**: build the semantic data to send to the cloud. Keep only the people count, object kinds, sensitive region kinds, and `privacy_risk_score`; leave out personal identifiers, region coordinates, and frame IDs

```bash
python3 problem_program.py --out-dir results_mine
```

Check that the face is hidden in `results_mine/frame_blurred.jpg` and that the newest `.json` under `received/` contains no coordinates or identifiers. Compare with the reference program.

## 5. Compare and discuss

Fill in the table to compare the four configurations.

| Aspect | A | B | C | D |
|---|---|---|---|---|
| What left the PC | | | | |
| Clues that identify a person in what left (face, clothing, text, place) | | | | |
| Accuracy of the AI's description | | | | |
| Time | | | | |
| Cloud cost (would a real service charge?) | | | | |

Things to think about:

1. If you share data with people in the neighborhood for crime prevention or monitoring, which configuration would you choose, and why?
2. How could you reduce the clues that remain in C even after faces are blurred (e.g. drop clothing colors, also hide text regions, lower the resolution)?
3. What could you add to the semantic data in D so that the AI does not misjudge? The more you add, what becomes more likely to leave the PC?
4. Combined with the purpose (`purpose`) of an IW3IP Consent VC ([Authenticate the data provider (Consent VC / Stage 1)](ha-ssi-wallet.md)) or the tiered-access Tiers ([Tier the response by trust (DataUserVC / Stage T)](data-user-vc-tiered.md)), which configuration would you allow for which party?

## 6. Common issues

- **`Face detector model not found`**: the face detector model (`publisher/models/face_detection_yunet_2023mar.onnx`) is missing. Check that you run the programs inside the course repository, and update it (`git pull`).
- **D's semantic data is `{"people_count": 0, "objects": [], "sensitive_region_types": [], "privacy_risk_score": 1.0}`**: the publisher's analysis failed. At the top of the course repository, run `docker compose -f infra/docker-compose.yml logs publisher | grep "semantic analyze failed"` to see why. Update the course repository (`git pull`) and restart the publisher with `--build`. Without `SEMANTIC_ANALYZER_BACKEND=vision`, a fixed mock result is returned.
- **B says `skipped: local VLM not reachable`**: check that Ollama is running (`docker ps`) and listening on port 11434.
- **It takes too long**: on a CPU-only PC one description takes from tens of seconds to several minutes or more. Answers are capped at 120 tokens. `answer_program.py` and `mock_cloud_server.py` each wait up to 600 s per request by default. To wait longer, give the same `--timeout` to both. In A, C, and D the mock cloud asks the local Ollama inside the client's request, so raising only `answer_program.py`'s value does not help: the mock still gives up at 600 s and answers `HTTP 504`. For example, stop the mock cloud, start it again with `python3 mock_cloud_server.py --port 18080 --ollama-url http://localhost:11434 --ollama-model moondream --timeout 1200`, and add `--timeout 1200` to `answer_program.py` as well. A configuration that exceeds the wait is recorded as `timed out after ... s` instead of an answer, and the remaining configurations still run. To check only the flow, start the mock cloud without `--ollama-url` (`python3 mock_cloud_server.py --port 18080`). It does not forward to the local Ollama and returns a canned answer (one that only states how much image and text it received) at once, so A, C, and D finish quickly.
- **The camera cannot be opened**: see the troubleshooting of [Detect with a USB webcam (OpenCV)](webcam.md), or pass an image with `--image`.

## 7. Clean up

Stop the mock cloud in Terminal 2 with Ctrl+C, then delete the frames you took and the data the mock cloud received. This moves to `examples/hands_on/privacy_compare` to delete them, then returns to the top of the course repository before stopping the containers.

```bash
cd ~/program/Blockchain_IoT_Marketplace/examples/hands_on/privacy_compare
rm -rf results results_mine received
cd ~/program/Blockchain_IoT_Marketplace
docker compose -f infra/docker-compose.yml --profile vlm down
```

The next page also uses the Ollama container (`iw3ip-ollama`). Keep it if you go on to the next page. Only if you do not, remove it with `docker rm -f iw3ip-ollama`.

On this page, the only thing sent to the publisher is configuration D's `/semantic/analyze`. `/semantic/analyze` analyzes the image and returns the semantic data without storing the image, so there are no images to delete from the publisher's volume. If images you sent on the previous page are still there, delete them as described in [Clean up](local-vlm-distribution.md#clean-up) on the previous page.

If you no longer need only the moondream model this page downloaded (about 1.7 GB), delete it with `docker exec iw3ip-ollama ollama rm moondream` before removing the container. The `iw3ip_ollama` volume may also hold models downloaded on other pages (for example `qwen3.5:4b` of the next page, about 3.3 GB). `docker volume rm iw3ip_ollama` deletes the whole volume, including those. Check what it holds with `docker exec iw3ip-ollama ollama list` before deleting it.

## Next steps

Next is [Search stored VLM captions in natural language](vlm-caption-search.md). You collect the captions attached in §3.1 into a record and search it with a local LLM.

- First stop the mock cloud AI and the publisher, as in [7. Clean up](#7-clean-up). The next page also uses the Ollama container (`iw3ip-ollama`, port 11434): if you did not run `docker rm -f iw3ip-ollama`, you can keep using it; if you removed it, §1 of the next page starts it again.
- The LLM model of the next page (`qwen3.5:4b`) goes into the same volume (`iw3ip_ollama`). Keeping the volume saves downloading it again.

## Related pages

- [Enrich camera data with a local VLM](local-vlm-distribution.md) — distribute semantic data from a local VLM on the platform
- [Tier by semantic level (VLM and semantic representation / Stage T)](data-user-vc-tiered-semantic.md) — vary face blurring and descriptions by the receiver's trust
- [Detect with a USB webcam (OpenCV)](webcam.md) — basics of camera capture
