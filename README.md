
![Health Guardian Cover](src/Write-up_Img/Cover.png) 
> ⚡ **Want to use this without a GPU?** Health Guardian is now live as a plug-and-play **AI Agent Skill (`v1.2.0`)** for Claude Code, Codex CLI, Cursor, Gemini CLI & 27+ agents → **[Get it on Agensi.io](https://www.agensi.io/skills/health-guardian-safety-agent)**

## Overview
Health Guardian is an AI safety agent developed for the Build with Gemma: TFUG Prayagraj [AI Prayagraj] competition. It addresses a real and urgent problem in healthcare: in areas with limited medical access, people often have to make important health decisions on their own. A patient managing a chronic condition may take several medications and then develop a new symptom. In that moment, the question becomes critical: is it safe to take an over-the-counter painkiller, is this a routine side effect, or is it a dangerous sign that requires urgent help?

## The Core Problem
This is not just a technical challenge; it is a social and healthcare problem. In underserved communities, rural areas, and low-resource settings, many people do not have immediate access to a pharmacist, doctor, or reliable medical guidance. A simple web search may give advice that is either too cautious or too risky. In such situations, wrong decisions can lead to serious harm:

- Missing a genuine emergency
- Overloading emergency services for a minor issue
- Taking unsafe medication combinations
- Misunderstanding medical instructions or medication labels

Health Guardian was created to help people make safer decisions in these moments. It is designed to be a trustworthy first layer of support for users in places where high-quality medical guidance is often harder to find.

Health Guardian is not a chatbot that answers confidently from memory. It follows a strict safety discipline:

**See → Reason → Verify → Act**

Gemma 4 perceives the situation, reasons about what needs checking, verifies every claim against real tools before committing to an answer, and only then acts — with a deterministic safety layer that controls the final urgency decision.

## What We Built
Given a symptom description, an optional photo of a medication label, and an optional location, Health Guardian can:

1. **Perceive** —> if a photo is provided, Gemma 4 extracts only what is visibly legible, such as medication name, dosage, or warnings.
2. **Reason** —> using Gemma 4's native thinking mode, it decides what needs verification.
3. **Verify** —> it calls one or more of four tools: a drug interaction checker, a red-flag symptom checker, a facility locator, and a medication reference lookup.
4. **Act** —> it returns a structured triage level, the evidence behind it, and a full audit trail, reviewed by a deterministic Safety Gate before anyone sees it.

![System Architecture](src/Write-up_Img/Health-Guargian_Arch.png)

## Key Technical Contributions
### 1. Native function calling, hardened against real-world variation
Gemma 4 does not always request tools in one fixed syntax. Across real runs, it was observed to use multiple formats, including native tool-call tags and different JSON structures. To make the pipeline reliable, the system was designed to recognize multiple tool-call patterns and recover from them robustly.

![Tool-call Format Handling](src/Write-up_Img/Tool-Calls-fixed.png)

### 2. A Safety Gate outside the model
Gemma proposes a triage level, but a deterministic safety function can only escalate it, never downgrade it, based on what the tools actually verified. This prevents overconfident or under-verified outputs from reaching the user.

### 3. Defense against unverified claims
The system was designed to avoid hallucinated or fabricated responses. It checks whether a tool was actually called and whether its result was verified, rather than trusting empty or weak-looking outputs from the model.

### 4. Two-stage multimodal perception
Rather than asking Gemma to diagnose a photo directly, the image pipeline separates perception from reasoning. The model first extracts visible information from the image, and only then decides what needs to be verified.

## Agent Responses
The following examples show real-style outputs produced by the agent in response to different scenarios:

### Emergency Case

> Q1. **"My father has severe chest pain and is sweating, we're in Nasr City, what should we do?"** 

![Emergency Response](src/Agent_Results/Emergency.png)

### Emergency Case 2

> Q2. **"My grandmother suddenly can't move her right arm and her words are slurred, what should we do?"**

![Emergency Response 2](src/Agent_Results/Emergency2.png)

### Routine Case

> Q3. **Is it safe to take Metformin with turmeric supplements**  

![Routine Response](src/Agent_Results/Routine.png)

### Routine Case 2

> Q4. **"My daughter has a fever, can I give her this medicine? I'm not sure what it's for."** *(with Complex read photo, we can see photo in my Repo)*

![Routine Response 2](src/Agent_Results/Routine2.png)

### Self-care Case

> Q5. **"I stayed up all night studying and now I have a mild headache and feel tired, should I worry?"**  

![Self-care Response](src/Agent_Results/Self-care.png)

> Note: Every answer shown is the actual, reproducible output of the notebook — not a curated response.


## Why This Matters
Medication errors and missed emergency symptoms are preventable sources of harm, especially for people without immediate access to a pharmacist or doctor. Health Guardian does not replace a clinician, but it can provide a fast, evidence-based first read: something to watch, or something to act on now.

## Testing and Validation
The project was tested through both automated regression tests and end-to-end runs of the full pipeline. The validation covered:

- Text-only triage scenarios
- Image-based evidence extraction
- Drug interaction checks
- Red-flag symptom reasoning
- Facility lookup behavior
- Safety Gate escalation logic

## Impact

![World-Health](src/Write-up_Img/World-Health.png)

According to the 2025 UHC Global Monitoring Report (WHO/World Bank), 4.6 billion people worldwide still lack access to essential health services, and 2.1 billion face financial hardship paying for care — 1.6 billion of them pushed into or deeper into poverty by health costs alone. Medication errors alone cause at least one preventable death every day in the US, with low- and middle-income countries losing roughly twice as many healthy years of life to the same kinds of failures.

Health Guardian is built directly against that gap. It needs no clinic visit and no pharmacist on call — a photo of a medication label, a plain-language symptom description, and an optional location are enough. The drug-interaction and medication-lookup tools target the single most common failure behind preventable medication harm: giving or combining something without knowing what it actually does. The red-flag checker and Safety Gate target the other failure: mistaking an emergency for something routine, or the reverse.

Health Guardian does not replace a clinician (every response carries that disclaimer explicitly), but it gives a fast, evidence-backed first read exactly where the gap the WHO describes is widest.

## 🚀 Quick Start

### Requirements
- A Kaggle account, with the Gemma 4 model license accepted (see Option 1, step 2)
- A GPU runtime — the model loads in `bfloat16`, so CPU-only will not run at a usable speed
- ~5–10 minutes for install + model load before the first cell output appears

### Option 1: Run on Kaggle (recommended — this is the exact environment every result in the Write-up was produced in)
1. Open the notebook: `src/health-guardian-ai-safety-agent.ipynb` (or the public Kaggle link in the Write-up)
2. In the right-side panel, click **Add Input** → search **Gemma 4** → attach the Transformers variant (`google/gemma-4`, `gemma-4-e4b-it`)
3. Set **Settings → Accelerator → GPU** (T4 x2 or P100)
4. Run **File → Save & Run All**
   - The "options 2 (I Recommended)" cell auto-detects the attached model under `/kaggle/input` — no path editing needed
   - The Gradio demo cell (last cell) is commented out on purpose, so the notebook can finish a full run without a live server blocking it. To try the interactive UI yourself: open that cell, remove the `#` marks, and run it — a public `https://...gradio.live` link will be printed below it

### Option 2: Google Colab / Local
1. Get a `kaggle.json` API token from your Kaggle account settings and place it at `~/.kaggle/kaggle.json` (or set the `KAGGLE_USERNAME` / `KAGGLE_KEY` environment variables) — needed to download the gated Gemma 4 weights outside Kaggle's own notebook environment
2. Install dependencies:
```bash
   pip install -q pydantic gradio kagglehub
   pip install -q git+https://github.com/huggingface/transformers.git
```
   (Gemma 4 support requires the latest `transformers` built from source — not yet on the stable PyPI release at the time of writing)
3. In the notebook, use the **"options 1"** cell instead of "options 2" (uncomment it, comment out "options 2") — it downloads the model directly via `kagglehub.model_download(...)` instead of relying on Kaggle's `/kaggle/input` mount
4. A CUDA-capable GPU is required
5. Run all cells top to bottom, in order

### Reproducibility notes
- Every output currently saved in the notebook was produced with **Option 1 (Kaggle)**, running top to bottom in a single pass
- Gemma 4's sampling is stochastic, so exact wording will vary slightly between runs — triage levels and tool-call behavior stay stable (see *Limitations*)
- The 15 regression tests use a mocked `generate()` function and need **no GPU or loaded model** — they can be run standalone to verify the parsing and Safety-Gate logic

## Limitations
The current reference datasets for drug interactions, red-flag symptoms, and facilities are small and illustrative rather than clinically exhaustive. The architecture is built to expand them over time, but the present version is not a substitute for professional medical advice.

## Future Directions
Possible next steps include:

- Replacing the demo facility directory with a real geolocation API
- Expanding medication and interaction datasets using licensed clinical sources
- Adding a human-review loop for ambiguous or high-risk edge cases
- Improving multimodal robustness for diverse medication labels and image conditions

## Project Status
This project is a functional prototype focused on trustworthy AI, safety-first reasoning, and evidence-based triage in a high-stakes domain.

---

## ⚡ Use Health Guardian Directly Inside Your AI Agent (No GPU Required)

> **Skip the Kaggle setup, GPU runtime, and model downloads.** Health Guardian is now available as a ready-to-run **`SKILL.md` agent skill** on **Agensi** — plug it straight into **Claude Code, Codex CLI, Cursor, Gemini CLI, VS Code Copilot**, and 27+ compatible agents.

<p align="center">
  <a href="https://www.agensi.io/skills/health-guardian-safety-agent">
    <img src="https://img.shields.io/badge/Get_the_Skill_on_Agensi-v1.2.0-10B981?style=for-the-badge&logo=shield&logoColor=white" alt="Get Health Guardian Safety Agent on Agensi" />
  </a>
  <img src="https://img.shields.io/badge/No_GPU-Zero_API_Keys-1D4ED8?style=for-the-badge" alt="No GPU, Zero API Keys" />
  <img src="https://img.shields.io/badge/Safety_Gate-Deterministic-B45309?style=for-the-badge" alt="Deterministic Safety Gate" />
</p>

### What's upgraded in the Agent Skill (`v1.2.0`)?

| Feature | Research Notebook (This Repo) | Agensi Agent Skill (`v1.2.0`) |
| --- | --- | --- |
| **Setup & Hardware** | Kaggle + CUDA GPU + Gemma 4 weights | **Zero GPU, zero API keys, instant use** |
| **Drug-Interaction Pairs** | 15 curated pairs | **30 pairs** (expanded with FDA / NIH / NHS / MedlinePlus guidance) |
| **Red-Flag Patterns** | 8 keyword patterns | **16 patterns** with **natural-language regex matching** |
| **Reference Medications** | 13 medications | **31/31 matched entries** + **24 global brand/generic aliases** (`Coumadin`, `Advil`, `Tylenol`, `Panadol`, `Brufen`, `Bactrim`, etc.) |
| **Facility Guidance** | 4 Cairo demo entries | **Global-ready** (no hard-coded demo clinics; directs urgent cases to local emergency services) |
| **Safety Gate & Audit** | Deterministic escalation + schema check | **Hardened one-way Safety Gate**, case-safe severity normalization, fail-safe JSON error handling |

### Who is this for?
- **Developers & teams** who want a verified, non-downgradeable health-safety triage layer inside their AI coding or chat agent in seconds.
- **Global users** who need reliable medication interaction screening, two-stage label photo reading, and structured triage cards without running a local LLM.

<p align="center">
  👉 <strong><a href="https://www.agensi.io/skills/health-guardian-safety-agent">Install Health Guardian Safety Agent on Agensi.io →</a></strong>
</p>

<sub>*Preliminary safety assessment only — not a substitute for professional medical advice, diagnosis, or emergency care.*</sub>
