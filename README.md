<p align="center">
  <img src="assets/banner.svg" alt="Shubha Achar: AI researcher & developer, software engineer, AI security & safety" width="100%">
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
    Q --> L["Teaching"]
    H --> T1["Reward hacking<br/><i>Silent Hacks</i> · TARA 🏅"]
    H --> T2["Secret knowledge<br/><i>taboo-elicitation-baselines</i>"]
    H --> T3["Secret loyalties<br/><i>secret-loyalties-audit</i>"]
    H --> T4["Collusion<br/><i>collusion-evidence-conditions</i>"]
    R --> T5["Confabulation<br/><i>mirage</i>"]
    R --> T6["Refusal under attack<br/><i>white-box</i>"]
    L --> T7["Mech-interp textbook<br/><i>mech-interp</i>"]
```

## AI safety research

| Project | What it found |
|---|---|
| **Silent Hacks: Hack First, Think Later** · *TARA capstone, 🏅 honourable mention* | On UK AISI's RL-trained Olmo-3.1-32B reward-hacking models, 70% of hacks happen *before* the reasoning a chain-of-thought monitor reads, so a pooled "silent hack" rate over-credits the monitor. Proposes four reporting rules. A pre-registered activation probe found no signal beyond controls (AUROC 0.49). *Code going to UK AISI first, public release later.* |
| [**taboo-elicitation-baselines**](https://github.com/sdachar/taboo-elicitation-baselines) | Replicates *Eliciting Secret Knowledge* (Cywiński et al., 2025). Logit lens beats black-box attacks by about 40 points under sampled decoding, but the gap shrinks to −1 to +9 under greedy. Much of the reported white-box advantage depends on decoding. |
| [**collusion-evidence-conditions**](https://github.com/sdachar/collusion-evidence-conditions) | Four executable conditions for what counts as evidence of AI collusion, an audit of three published benchmarks against them, and a pre-registered canary test that passes all four. *Apart AI Collusion Sprint.* |
| [**secret-loyalties-audit**](https://github.com/sdachar/secret-loyalties-audit) | Uses activation probes to recover a secretly loyal model's hidden principal from 10 candidates without its trigger, with calibrated abstention. *Top 10%, Apart × Formation Research.* |
| [**mirage**](https://github.com/sdachar/mirage) | A confabulation detector that only needs the model's text: compare its open-book and closed-book answers. AUROC 0.89 vs 0.74 for semantic entropy (p = 0.016) at 2 forward passes instead of 11, roughly level with token log-prob. A pilot on Qwen2.5-3B. |
| [**white-box**](https://github.com/sdachar/white-box) | Extracts the refusal direction in Gemma-2-2b-it and measures how template jailbreaks move it, layer by layer. |
| [**mech-interp**](https://github.com/sdachar/mech-interp) | A hands-on mechanistic interpretability textbook: 17 chapters with notebooks and cheatsheets, from transformers from scratch to SAEs, circuits and auditing. |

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
