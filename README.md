# Plant Clinic Closed Loop: Insect Pest Identification

Team Tree Musketeers with Two Branches, GROW-TT track, AIIC Open-Source AI Hackathon 2026-27.
Licence: code Apache 2.0, documents CC BY 4.0.

A farmer photographs an insect and describes it. A small photo model gives an officer a **hint**
(top 3 guesses, or "unsure, refer to officer"). The officer confirms or corrects it, and the farmer
sees the reviewed answer. Consented, reviewed records are the basis for later model improvement.

The photo model covers **eight tomato pests only** (seven insects and one mite). It is a hint for an
officer, never a diagnosis.

## What is real and what is simulated
| Part | Status |
|---|---|
| Farmer and officer screens, priority, offline queue, trends | Working browser prototype. Data is held in browser memory and is lost on refresh. |
| Photo model hint | **Real but experimental.** MobileNetV3-small, 8 classes, runs on CPU through `server/app.py`. The weights (6 MB) are in `server/model/`. It is a separate service from the page; if the service is off, the page shows only the illustrative result. |
| Officer logins, database, real sync, model retraining | Not built. Described in `ARCHITECTURE.md`. |

Sample case records are synthetic. A human officer reviews every result.

## Run it
You need Node 18+ and, for the photo hint, Python 3.10+. Allow about 10 minutes, mostly for the
PyTorch download. The page and the photo service are two programs, so you need **two terminals**.

**1. The photo hint service (terminal 1, optional)**

The weights are already in `server/model/pest_hint_final.pt`. You only install and start the service.
```
python -m venv .venv
.venv\Scripts\activate          # Windows;  on Mac/Linux: source .venv/bin/activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -r server/requirements.txt
python server/app.py
```
The first `pip install` line installs the smaller CPU-only PyTorch. Without it, `pip install -r` downloads
a much larger default build, which also works.

Check it: open http://127.0.0.1:8000/health. It should show `"weights_found": true` and `"classes": 8`.
If port 8000 is busy, start it with `PORT=8001 python server/app.py` (Windows: `set PORT=8001` first) and
start the page with `VITE_ML_URL=http://127.0.0.1:8001 npm run dev`.

**2. The page (terminal 2)**
```
npm ci
npm run dev          # open http://127.0.0.1:5173
```
Without the service the page still runs the full demo. `npm run build:standalone` makes a single
`Plant_Clinic_Closed_Loop.html` that opens by double-click. On Windows, `scripts\run_demo.bat` starts
both programs after the one-time installs above.

**3. Try it**

In the page, choose **Check an insect**, upload `samples/spodoptera exigua test image.jpeg`, pick a
description, then **Identify and send**. The case screen shows a "Photo model hint" box. For the sample
photo we got "Beet armyworm" at 96.9% confidence. Results on other photos will vary.

To check the service without the page: `python scripts/smoke_test.py "samples/spodoptera exigua test image.jpeg"`.
The full manual test list is in `docs/TEST_CHECKLIST.md`.

## Model evidence
See `results/`, `docs/model_card.md` and `docs/COMPONENTS.md`. On a locked public test set (598 images,
near-duplicates grouped): accuracy 0.771 (always guessing the commonest class: 0.201); with the 0.8
"unsure" rule it answers 73.7% of photos and is right 90.2% of the time when it answers. Accuracy falls to
about 0.60 on blurred or low-resolution photos. **Not yet measured:** local farm photos and non-target
insects. Public photos are lab or web style, so field accuracy is expected to be lower. Two species,
*Spodoptera exigua* and *S. litura*, are often confused with each other.

## Data and licences
Training photos: "A database of eight common tomato pest images" (Huang and Chuang, Mendeley Data,
DOI 10.17632/s62zm6djd2.1), CC BY 4.0. Every component, its version and its licence are listed in
`docs/COMPONENTS.md` and `THIRD_PARTY_DEPENDENCIES_AND_LICENCES.md`.

## Layout
`main.jsx`, `styles.css`: the page. `server/`: photo hint service and weights. `samples/`: a test photo.
`scripts/`: demo launcher and service smoke test. `notebooks/`: training notebook. `results/`: logs,
results table, model card draft. `docs/`: components, model card, demo run sheet, test checklist.
`ARCHITECTURE.md`, `THIRD_PARTY_DEPENDENCIES_AND_LICENCES.md`.
