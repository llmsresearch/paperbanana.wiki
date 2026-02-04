# Agent Details

PaperBanana uses five specialized agents across two pipeline phases. This page covers each agent's role, inputs, outputs, and the prompt templates driving its behavior.

## Phase 1: Linear Planning

### 1. Retriever

**Role**: Selects the most relevant reference examples from the curated dataset to provide in-context learning demonstrations for the Planner.

**Input**: Source methodology text, reference dataset

**Output**: Ranked list of reference examples (methodology text + diagram pairs)

**How it works**: The Retriever computes semantic similarity between the input methodology text and each reference example's methodology text. It returns the top-k most similar examples (default: 10, configurable via `pipeline.num_retrieval_examples`).

**Prompt**: `prompts/diagram/retriever.txt`

**Why it matters**: The quality of retrieved examples directly shapes the Planner's output. If the retrieved examples show clean, well-structured diagrams for similar system architectures, the Planner produces better descriptions. Poorly matched examples lead to irrelevant diagram structures.

### 2. Planner

**Role**: Generates a detailed textual description of what the target diagram should look like.

**Input**: Source methodology text, caption/communicative intent, retrieved reference examples

**Output**: Structured text description specifying components, spatial layout, connections, labels, and visual hierarchy

**How it works**: The Planner uses in-context learning. The retrieved reference examples serve as few-shot demonstrations of the mapping from methodology text to diagram description. The Planner sees each reference's (methodology text → diagram description) pair and produces a new description for the input text.

**Prompt**: `prompts/diagram/planner.txt`

**Why it matters**: This is where the pipeline makes its core structural decisions. The Planner determines what components appear in the diagram, how they're arranged, and how they connect. Downstream agents refine but don't fundamentally restructure.

### 3. Stylist

**Role**: Refines the Planner's description for visual aesthetics.

**Input**: Planner's description, style guidelines

**Output**: Refined description with aesthetic improvements

**How it works**: The Stylist applies conference-style formatting guidelines (based on NeurIPS conventions) to the Planner's raw description. This includes color palette recommendations, layout proportions, typography, arrow styles, and general visual clarity improvements.

**Prompt**: `prompts/diagram/stylist.txt`

**Guidelines loaded from**: `data/guidelines/`

**Why it matters**: Without the Stylist, diagrams tend to be functional but visually bland or inconsistent. The Stylist ensures the description includes enough visual specification for the Visualizer to produce polished output.

## Phase 2: Iterative Refinement

### 4. Visualizer

**Role**: Renders a textual description into an image.

**Input**: Styled diagram description

**Output**: Generated image

**How it works**: For methodology diagrams, the Visualizer calls Gemini 3 Pro's image generation with the styled description as the prompt. For statistical plots, it takes a different path: it generates Matplotlib Python code via the VLM, then executes that code to produce the image.

**Prompt**: `prompts/diagram/visualizer.txt` (diagrams), `prompts/plot/visualizer.txt` (plots)

**Why it matters**: This is the only agent that produces pixels. Its output quality depends on both the description quality (from upstream agents) and the image generation model's capabilities.

### 5. Critic

**Role**: Evaluates the generated image and produces a revised description addressing any issues.

**Input**: Generated image, source methodology text, caption, current description

**Output**: Evaluation scores, revised description for next iteration

**How it works**: The Critic uses the VLM's vision capabilities to analyze the generated image. It checks faithfulness against the source text, readability of labels and layout, and overall visual quality. It then produces a revised description that addresses specific problems (e.g., "the routing module is missing," "labels on the decoder block are overlapping").

**Prompt**: `prompts/diagram/critic.txt`

**Why it matters**: The iterative refinement loop is what separates PaperBanana from single-shot generation. Each Critic pass identifies concrete problems and the revised description guides the next Visualizer attempt toward fixing them.

## Agent Implementation

All agent implementations live in `paperbanana/agents/`:

```
paperbanana/agents/
├── __init__.py
├── retriever.py
├── planner.py
├── stylist.py
├── visualizer.py
└── critic.py
```

Each agent is a class that takes a provider (VLM or image generation) and exposes an async `run()` method. The pipeline orchestrator in `paperbanana/core/` handles sequencing and data passing between agents.
