# From Documents to Training Data

A hands-on lab that teaches AI engineers and practitioners how synthetic data
generation works end to end, using the [sdg_hub](https://github.com/Red-Hat-AI-Innovation-Team/sdg_hub)
library and the Basic Fantasy RPG rulebook as a domain document.

This lab is standalone. It does not depend on or assume any other lab or course.
It is designed for a 2 to 3 hour session, and every notebook builds on the one
before it.

## Who this is for

You should take this lab if you are an AI engineer, ML practitioner, or technical
leader who needs to understand synthetic data generation beyond the surface level.
You will not just run a pipeline. You will see why it exists, watch a model fail
without it, discover the tools that make it work, prepare real data, run generation,
score the results, and review quality by hand.

## The escalation principle

This lab starts from a specific premise: you have already tried retrieval-augmented
generation and determined that it is not sufficient for your use case. Synthetic
data generation is not a shortcut. It is what you do when you need to teach a model
new knowledge, not just look it up at inference time. Notebook 00 explains this
framing in detail.

## Prerequisites

Before starting, make sure you have the following ready.

**Software:** Python 3.12 or later, JupyterLab, and pip.

**API access:** An API key and endpoint URL for a Model-as-a-Service instance
running Granite or another compatible model. Copy `.env.example` to `.env` and
fill in your credentials.

**Domain document:** The Basic Fantasy RPG core rulebook, downloaded as a PDF and
converted to markdown. See `docs/DOWNLOAD_INSTRUCTIONS.md` for step-by-step
instructions.

## Setup

```bash
git clone https://github.com/FrankLaVigne/SDGLab.git
cd SDGLab
cp .env.example .env
# Edit .env with your API key and endpoint
jupyter lab
```

Each notebook installs its own Python dependencies in the first cell. You do not
need to run a separate requirements file.

## Lab sections

| Section | Notebook | What you will do |
|---------|----------|-----------------|
| 00 | Orientation | Set the mental model for why synthetic data generation exists |
| 01 | Why it fails | Ask a model questions it cannot answer and see it hallucinate |
| 02 | Pipeline discovery | Explore sdg_hub flows, find the right pipeline, inspect its schema |
| 03 | Data preparation | Chunk the rulebook and build a valid input dataset |
| 04 | Dry run | Test the pipeline on a single sample before committing to a full run |
| 05 | Generation and scoring | Run full generation, score results, filter by quality |
| 06 | Quality review | Inspect outputs by hand and reflect on what to improve |

## Prebuilt fallback

The `prebuilt/` folder contains pre-generated JSONL outputs from a completed run
of the generation pipeline. If you cannot connect to an API endpoint, or if you
want to skip ahead to the review and analysis notebooks, load the prebuilt data
instead. Notebook 05 includes a flag to switch between live generation and the
prebuilt fallback.

## License

This lab is provided for educational purposes. The Basic Fantasy RPG rulebook is
released under the Open Game License by Chris Gonnerman. See
https://www.basicfantasy.org for details.
