# Hi, I'm Shubha Achar 👋

I work on **AI safety**: interpretability, secret-knowledge elicitation, and evaluations that check
what a result actually supports. Most of my repos are small, pre-registered experiments on open
models. Each one states its baseline and falsifier up front and reports nulls and retractions.

Developer at **DigiCert** · just completed **TARA** · previously **ARENA**

## Selected work

| Project | What it found |
|---|---|
| [**taboo-elicitation-baselines**](https://github.com/sdachar/taboo-elicitation-baselines) | Replicates *Eliciting Secret Knowledge* (Cywiński et al., 2025). Logit lens beats black-box attacks by about 40 points under sampled decoding, but the gap shrinks to −1 to +9 under greedy. Much of the reported white-box advantage depends on decoding. |
| [**collusion-evidence-conditions**](https://github.com/sdachar/collusion-evidence-conditions) | Four executable conditions for what counts as evidence of AI collusion, an audit of three published benchmarks against them, and a pre-registered canary test that passes all four. *Apart AI Collusion Sprint.* |
| [**mirage**](https://github.com/sdachar/mirage) | A confabulation detector that only needs the model's text: compare its open-book and closed-book answers. AUROC 0.89 vs 0.74 for semantic entropy (p = 0.016) at 2 forward passes instead of 11, roughly level with token log-prob. A pilot on Qwen2.5-3B. |
| [**white-box**](https://github.com/sdachar/white-box) | Extracts the refusal direction in Gemma-2-2b-it and measures how template jailbreaks move it, layer by layer. |
| [**secret-loyalties-audit**](https://github.com/sdachar/secret-loyalties-audit) | Detection and auditing of covertly loyal model organisms. *Apart × Formation Research hackathon.* |
| [**mech-interp**](https://github.com/sdachar/mech-interp) | A hands-on mechanistic interpretability textbook: 17 chapters with notebooks and cheatsheets, from transformers from scratch to SAEs, circuits and auditing. |

## How I work

- **Baseline first.** A new signal has to beat the strongest cheap alternative at matched compute.
- **Pre-register, then run.** Hypotheses and falsifiers are written down before any data is seen.
- **Report what breaks.** Nulls, retractions and confounds go in the README, not a footnote.

**Tools:** Python · PyTorch · TransformerLens · nnsight · HF Transformers · SAEs · Modal / Colab / Kaggle
