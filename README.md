# Flood Eyes

**Flood Hub forecasts the flood. Flood Eyes measures it.**

Flood Eyes aims to estimate live street-level flood depth from crowdsourced photos, using Gemini to read
reference objects (tyres, kerbs, people) and deterministic code to turn the depth into a passability
verdict. It was started for the Google Cloud AI Builder Cup 2026 (Sustainability & Social Impact). The
full design is in [PLAN.md](PLAN.md).

> **Warning: not safe for real navigation or safety decisions.** This is an early research prototype.
> Its depth estimates have not been validated (see [Evaluation](#evaluation)), its reference heights are
> unverified ([docs/reference-heights.md](docs/reference-heights.md)), and it must not be used to decide
> whether to drive, walk or send anyone through floodwater. Never enter floodwater on the strength of
> this software. Follow official local flood warnings.

## What works today
- **Depth agent** (`backend/app/agents/`): sends a photo and a versioned prompt (`depth_v1.md`,
  `depth_v2.md`) to Gemini and validates the reply against a Pydantic schema. Its accuracy has not been
  measured yet.
- **Passability rules** (`backend/app/fusion/passability.py`): deterministic code that maps a depth band
  to a verdict per vehicle class, shifting one band deeper for moving water.
- **City config** (`backend/cities/blr.yaml`): Bengaluru thresholds and reference heights. All reference
  heights are currently unverified.
- **Evaluation toolkit** (`eval/`): fetches openly licensed photos from Wikimedia Commons, a two-person
  labelling app, agreement and adjudication, and a metrics runner.
- **Tests:** 9 unit tests (`pytest`).

## Planned (not built)
Everything else in [PLAN.md](PLAN.md): the photo-intake pipeline, WhatsApp/Telegram bot, mobile report
page, fusion of multiple reports, public dashboard, water-spread prediction, routing, and Cloud Run /
Firebase deployment. None of it exists in this repository yet.

## Setup
Tested from a fresh clone with Python 3.13 on macOS (the project requires Python 3.12 or newer).

```bash
cd backend
python3 -m venv .venv && .venv/bin/pip install uv
.venv/bin/uv pip install --python .venv/bin/python -e ".[eval]" pytest pytest-asyncio ruff
.venv/bin/pytest -q            # expected: 9 passed
```

Running the depth agent needs a Gemini API key. Copy `.env.example` to `.env` at the repo root and set
`GEMINI_API_KEY`. Never commit `.env`. The model IDs in `.env.example` are configuration and have not
been checked against what your key can access.

## Usage example
The passability rules run without any API key:

```python
# run from backend/
from app.config import load_city
from app.fusion.passability import passability_for

city = load_city("blr")
print(passability_for("30to60", "still", city))
# {'two_wheeler': 'no', 'car': 'no', 'ambulance': 'no', 'bus': 'caution'}
```

## Evaluation
**Not yet run.** No labels exist, so there are no accuracy numbers. Nothing in this repository claims a
measured accuracy.

The plan's targets are car-passability accuracy of at least 80% and a false-safe rate of at most 10%.
Results will be published here whether or not they meet those targets.

Dataset: 36 openly licensed photos in `eval/data/manifest.csv`, all in the `dev` split. Labels must come
from two independent people (see [eval/LABELING_GUIDE.md](eval/LABELING_GUIDE.md)):

```bash
backend/.venv/bin/python eval/label_server.py --labeller a                  # http://localhost:8765
backend/.venv/bin/python eval/label_server.py --labeller b --port 8766
backend/.venv/bin/python eval/adjudicate.py            # resolve eval/labels/conflicts.csv, then:
backend/.venv/bin/python eval/adjudicate.py --resolve
backend/.venv/bin/python eval/run_depth_eval.py --models gemini-3.8-flash --prompts v1,v2 --split dev
```

Each run makes one API call per labelled photo per model and prompt, and writes results to
`eval/results/`.

## Limitations
- Depth accuracy is unmeasured; the evaluation set is small (36 photos) and drawn from Wikimedia
  Commons, so it will not represent real citizen photos.
- Reference heights are unverified, and at least one looks wrong (see
  [docs/reference-heights.md](docs/reference-heights.md)).
- Passability thresholds in `blr.yaml` are assumptions, not engineering guidance.
- Only Bengaluru has a city config.
- The default models are preview-era model IDs that may change.

## Repo layout
- `backend/app/agents/`: Gemini agents and versioned prompts
- `backend/app/models/`: structured-output schemas
- `backend/app/fusion/passability.py`: deterministic passability rules
- `backend/cities/`: per-city config
- `eval/`: dataset tools, labelling app, metrics, evaluation runner
- `docs/`: supporting documents

## Licence
Code is licensed under [Apache-2.0](LICENSE).

**Evaluation photos are not covered by that licence.** Each photo keeps its own licence, author and
source, listed in [`eval/data/manifest.csv`](eval/data/manifest.csv). The images themselves are not
stored in this repository; fetch them with `eval/fetch_commons.py` and respect each photo's licence
and attribution requirements when reusing them.
