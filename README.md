<p align="center">
  <img src="assets/banner.svg" alt="Shubha Achar: software engineer, AI researcher & developer, AI security & safety" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shubha-dhananjaya-achar-766979212/"><img src="https://img.shields.io/badge/LinkedIn-Shubha%20Achar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/AcharShubha"><img src="https://img.shields.io/badge/X-@AcharShubha-000000?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <img src="https://img.shields.io/badge/TARA-honourable%20mention-8250df?style=flat-square" alt="TARA honourable mention">
  <img src="https://img.shields.io/badge/papers-2%20peer--reviewed-1a7f37?style=flat-square" alt="2 peer-reviewed papers">
</p>

I build secure systems and study how AI models hide things. My engineering work covers
software supply-chain security, cryptography and distributed systems. My research is on hidden
model behaviour: **secret loyalties, secret knowledge and reward hacking**. Each experiment is
pre-registered, tested against strong baselines, and reported with its nulls.

- 🎓 **TARA** (AI safety research cohort, ARENA curriculum): **honourable mention** for my capstone, *Silent Hacks*
- 📄 Two peer-reviewed ML papers, both as co-first author (Springer Nature 2026 · Taylor & Francis 2025)
- 🏆 Top 10% of 179 projects, Apart Secret Loyalties Hackathon · MATS 2026 mentor selection · Winner, Hallothon 2021 (1st of 700 teams)

## Results at a glance

<p align="center">
  <img src="assets/results.svg" alt="70% of reward hacks happen before the reasoning a CoT monitor reads; white-box lead on Taboo falls from +40 to at most +9 points under greedy decoding; mirage reaches 0.89 vs 0.74 AUROC at 2 vs 11 forward passes" width="100%">
</p>

## Research map

```mermaid
flowchart LR
    Q(["Can we tell what a model<br/>is really doing?"])
    Q --> H["Hidden behaviour"]
    Q --> R["Reliable signals"]
    Q --> L["Teaching & tooling"]
    H --> T1["Reward hacking<br/><i>Silent Hacks</i> · TARA 🏅"]
    H --> T2["Secret knowledge<br/><i>taboo-elicitation-baselines</i>"]
    H --> T3["Secret loyalties<br/><i>secret-loyalties-audit</i>"]
    H --> T4["Collusion<br/><i>collusion-evidence-conditions</i>"]
    R --> T5["Confabulation<br/><i>mirage</i>"]
    L --> T7["Textbook + researcher handbook<br/><i>mech-interp</i>"]
    L --> T6["Refusal-direction toolkit<br/><i>white-box</i>"]
```

## AI safety research

Only finished work with numbers behind it.

### 🔎 Auditing hidden behaviour

| Project | What it found |
|---|---|
| **Silent Hacks: Hack First, Think Later** · *TARA capstone, 🏅 honourable mention* | On UK AISI's RL-trained Olmo-3.1-32B reward hackers, **70% of hacks are written before the reasoning** a chain-of-thought monitor reads, so a pooled "silent hack" rate over-credits the monitor. A blind hand-label audit of the released label scored κ 0.90. A pre-registered within-group activation probe found nothing beyond controls (AUROC 0.49). Proposes four reporting rules. *Code goes to UK AISI first, public release later.* |
| [**taboo-elicitation-baselines**](https://github.com/sdachar/taboo-elicitation-baselines) | Reproduces *Eliciting Secret Knowledge* exactly (logit lens 84.0 vs 84.0 published), then runs the black-box baselines the paper didn't. The white-box lead is **about +40 points under sampled decoding but −1 to +9 under greedy**. Exact-match scoring undercounts by up to 12 points. The lead also grows with organism hardening, from +0.3 to +36.6. The placebo floor is 0.00%. |
| [**secret-loyalties-audit**](https://github.com/sdachar/secret-loyalties-audit) · *Apart × Formation Research, top 10% of 179* | Recovers a secretly loyal model's hidden principal **without its trigger**: 0.64 against at most 0.03 for 9 distractors (Fisher p = 2.7e-14). Uses a byte-identical control as an exact null and documents three instrument failures. |
| [**collusion-evidence-conditions**](https://github.com/sdachar/collusion-evidence-conditions) · *Apart AI Collusion Sprint* | Four executable conditions for evidence of AI collusion. Audits three published benchmarks against them: every condition that can be checked fails. A pre-registered canary passes all four, and the lockstep pricing turns out to be **compliance, not collusion**. |

### 🧪 Reliable signals

| Project | What it found |
|---|---|
| [**mirage**](https://github.com/sdachar/mirage) | A confabulation detector that **only needs the model's text**: compare its open-book and closed-book answers. AUROC 0.89 vs 0.74 for semantic entropy (p = 0.016) at 2 forward passes instead of 11. It's level with token log-prob but measures something different (Spearman 0.26). Constraining answers to a verbatim span is what makes it work. Builds on my Taylor & Francis paper. |

### 📚 Teaching & tooling

| Project | What it is |
|---|---|
| [**mech-interp**](https://github.com/sdachar/mech-interp) | A hands-on mechanistic interpretability textbook: chapters with notebooks and cheatsheets, from transformers from scratch to SAEs, circuits, probes in production and auditing. Includes a **researcher handbook** on research taste, prioritisation, experiment design, reading papers and shipping. |
| [**white-box**](https://github.com/sdachar/white-box) | A tested package for extracting the refusal direction in Gemma-2-2b-it and measuring how template jailbreaks shift it, layer by layer. Built for free Colab GPUs. |

## Engineering

2.5+ years building production security software:

- **Cryptography & PKI:** code signing, post-quantum keys (SLH-DSA), certificate rekey workflows
- **Supply-chain security:** SBOM import and signing, an AI Bill of Materials that scores model trustworthiness, dependency and CodeQL scanning
- **System design:** event-driven rule engines on Kafka across regions, and a concurrent bulk-signing worker pool in Go (75–80% faster)
- **Applied AI:** LLM insight pipelines where every number comes from code and the model only writes the prose, plus model bake-offs on 770 evaluation cards

## Publications

- **LVDCS: Minimising Doubts in Distance Learning**. Co-first author, *Springer Nature*, 2026.
- **Generative vs. Extractive QA for E-Learning Doubt Clarification**. Co-first author, *Taylor & Francis*, 2025.

## Toolbox

**Languages:** Go · Java · Python · C/C++ · JavaScript
**AI & safety:** PyTorch · Hugging Face · TransformerLens · nnsight · LoRA · activation probes · SAEs · LangGraph · LLM red teaming
**Security:** PKI · code signing · post-quantum crypto · SBOM / AI-BOM · CodeQL
**Platform:** Kafka · Spring Boot · Databricks · Docker · Kubernetes · AWS
