# Architecture Overview

PaperBanana uses a two-phase multi-agent pipeline with five specialized agents. This page explains how the pieces fit together.

## Pipeline Flow

```
Input (methodology text + caption)
    │
    ▼
┌─────────────────────────────────┐
│  Phase 1: Linear Planning       │
│                                 │
│  1. Retriever                   │
│     Selects relevant reference  │
│     examples via embedding      │
│     similarity                  │
│         │                       │
│         ▼                       │
│  2. Planner                     │
│     Generates detailed textual  │
│     description of target       │
│     diagram via ICL             │
│         │                       │
│         ▼                       │
│  3. Stylist                     │
│     Refines description for     │
│     visual aesthetics           │
└─────────┬───────────────────────┘
          │
          ▼
┌─────────────────────────────────┐
│  Phase 2: Iterative Refinement  │
│  (repeats up to 3 rounds)      │
│                                 │
│  4. Visualizer                  │
│     Renders description into    │
│     image via Gemini            │
│         │                       │
│         ▼                       │
│  5. Critic                      │
│     Evaluates image against     │
│     source, produces revised    │
│     description                 │
│         │                       │
│         └──► loop back to 4     │
└─────────────────────────────────┘
          │
          ▼
      Final image
```

## Phase 1: Linear Planning

### Retriever

The Retriever takes the input methodology text and selects the most relevant reference examples from the curated set of 13 methodology diagrams. Selection is based on semantic similarity between the input text and the reference descriptions.

The reference set spans four categories: Agent & Reasoning, Vision & Perception, Generative & Learning, and Science & Applications. By default, the top 10 examples are retrieved (configurable via `pipeline.num_retrieval_examples`).

### Planner

The Planner receives the input text, caption, and retrieved reference examples. Using in-context learning from the reference examples, it generates a detailed textual description of what the target diagram should look like. This description specifies components, their spatial arrangement, connections, labels, and visual hierarchy.

### Stylist

The Stylist refines the Planner's description by applying conference-style aesthetic guidelines (based on NeurIPS formatting conventions). This includes color palette choices, layout proportions, typography recommendations, and general visual clarity improvements. The guidelines are loaded from `data/guidelines/`.

## Phase 2: Iterative Refinement

### Visualizer

The Visualizer takes the styled description and renders it into an image. For methodology diagrams, it uses Gemini 3 Pro's image generation. For statistical plots, it generates and executes Matplotlib code instead.

### Critic

The Critic evaluates the generated image by comparing it against the original source context and caption. It scores the image on faithfulness and readability, then produces a revised description that addresses any issues found. This revised description feeds back into the Visualizer for the next iteration.

The refinement loop runs for a configurable number of iterations (default: 3). Each iteration typically improves layout clarity, label accuracy, and overall visual quality.

## Providers

The pipeline is designed with swappable providers. Currently supported:

| Component | Provider | Model |
|-----------|----------|-------|
| VLM (planning, critique) | Google Gemini | `gemini-2.0-flash` |
| Image Generation | Google Gemini | `gemini-3-pro-image-preview` |

See [Adding a New Provider](Adding-a-New-Provider) for how to add support for other models.

## Output

Each run saves to `outputs/run_<timestamp>/` containing:

- `final_output.png` - the final generated diagram
- `iteration_1.png`, `iteration_2.png`, etc. - intermediate results from each refinement round
- `planning.json` - the retrieved examples and generated descriptions
- `metadata.json` - run configuration, timing, and provider details
