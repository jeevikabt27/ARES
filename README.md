# ARES — LLM-Based Space Mission Design Assistant

An agentic assistant that helps design space mission concepts by combining an LLM (GPT-4.1) with real astronomical data and computational tools — rather than relying on the model's training-data approximations for physics-critical numbers.

Built for **Generative AI: Language Models (COMP47980)**, MSc Computer Science, University College Dublin.

## What it does

ARES answers space mission design questions (e.g. target selection, propulsion trade-offs, delta-v budgets, launch windows) by grounding its reasoning in:

- **File search / RAG** over a curated mission-design knowledge base (propulsion systems, planetary targets, mission heritage, exoplanet remote sensing, mission design fundamentals)
- **Code interpreter** for real orbital mechanics and delta-v calculations
- **Function calling** to live NASA APIs (JPL Horizons for ephemeris data, NeoWs for near-Earth object data) so figures reflect current data rather than stale training knowledge

## Why this approach

General-purpose LLMs are unreliable for precise physics calculations (orbital mechanics, launch windows) because they pattern-match rather than compute. ARES is designed so the model orchestrates tools instead of guessing — the LLM plans and explains, the tools compute.

## Tech Stack

- OpenAI GPT-4.1 (Responses API)
- File search (RAG) over a custom knowledge base
- Code interpreter for numerical computation
- Function calling to NASA JPL Horizons and NeoWs APIs
- Python / Jupyter Notebook

## Project Structure

```
ARES_SpaceMission.ipynb      # Main notebook — assistant logic and demo
ARES_mission_kb/              # Knowledge base used for file search / RAG
  mission_heritage.txt
  propulsion_systems.txt
  planetary_targets.txt
  exoplanet_remote_sensing.txt
  mission_design_fundamentals.txt
Project_Report.pdf            # Full write-up of design decisions and evaluation
```

## Author

Jeevika Bangalore Thanujkumar — MSc Computer Science (Data Science & AI), UCD
