# snv-judge-skill

A self-contained, model-bundled **Agent Skill** that wraps the SNV-judge v5 missense-variant pathogenicity ensemble (XGBoost + LightGBM + Isotonic calibration, 2,000 ClinVar variants, 547 genes, AUROC 0.9679) for use inside agentic coding tools — **Claude Code**, **opencode**, or any agent that can shell out to Python.

This is the skill packaging of the larger SNV-judge research project. The skill ships with the v5 model artifacts pre-bundled under [models/](models/) — no extra downloads, no API keys required for basic prediction.

For the LLM-driven ACMG clinical-report layer, any OpenAI-compatible endpoint works (DeepSeek, Moonshot/Kimi, Alibaba DashScope/Qwen, OpenAI, ...).

---

## What the agent can do

Given a missense SNV (by genomic coordinates **or** gene + protein change), the agent will:

1. Fetch SIFT / PolyPhen-2 / AlphaMissense / CADD / phyloP from Ensembl VEP and gnomAD allele frequency — all free APIs, no keys
2. Run the bundled XGBoost + LightGBM stacking ensemble with Isotonic calibration
3. Return calibrated **P(pathogenic)**, **ACMG 5-tier class** (P / LP / VUS / LB / B), and **per-feature SHAP contributions**
4. Optionally query **ClinVar** for ground truth alongside the prediction
5. Optionally synthesize a structured **ACMG-style clinical report** (中文 / English / summary) via a configurable LLM

---

## Repo layout

```
snv-judge-skill/
├── SKILL.md                       # Claude Code / Anthropic skill manifest (top-level)
├── README.md                      # this file
├── requirements.txt
├── .opencode/
│   └── agent/
│       └── snv-judge.md           # opencode subagent definition
├── scripts/
│   ├── predict.py                 # core prediction CLI + Python API
│   └── kimi_report.py             # OpenAI-compatible LLM clinical-report backend
├── models/                        # bundled v5 artifacts (~2 MB total)
│   ├── xgb_model_v5.pkl
│   ├── platt_scaler_v5.pkl
│   ├── train_medians_v5.pkl
│   ├── feature_cols_v5.pkl
│   └── shap_explainer.pkl
└── references/
    ├── acmg-criteria.md
    └── troubleshooting.md
```

---

## Install

### 1. Python dependencies

```bash
git clone https://github.com/<you>/snv-judge-skill.git
cd snv-judge-skill
pip install -r requirements.txt
```

### 2. Smoke test the CLI directly

```bash
# By coordinates (TP53 R175H — should classify as Pathogenic)
python scripts/predict.py 17 7674220 C T

# By gene + protein change
python scripts/predict.py --gene TP53 --protein R175H

# With ClinVar ground truth
python scripts/predict.py --gene BRCA1 --protein R1699W --clinvar
```

The CLI auto-loads the bundled `models/` directory. You can override with `--models-dir /path/to/other/models`.

---

## Use with Claude Code

Drop the entire `snv-judge-skill/` folder into one of:

- **User scope** — `~/.claude/skills/snv-judge/` (available everywhere)
- **Project scope** — `<your-project>/.claude/skills/snv-judge/` (available only in that project)

Claude Code reads `SKILL.md` at the top level and exposes the skill model-side. Then in any Claude Code session:

> "What's the predicted pathogenicity of TP53 R175H? Generate a clinical report in Chinese."

Claude will pick up the skill, run `python scripts/predict.py`, and synthesize a report.

---

## Use with opencode

This repo also includes an **opencode subagent definition** at `.opencode/agent/snv-judge.md`. Two ways to make opencode see it:

### Option A — project-local (recommended for testing)

Clone this repo into your opencode project directory. Opencode auto-discovers `.opencode/agent/*.md` definitions:

```bash
cd <your-opencode-project>
git clone https://github.com/<you>/snv-judge-skill.git
# .opencode/agent/snv-judge.md is now visible to opencode
```

### Option B — user-global

Copy `.opencode/agent/snv-judge.md` into `~/.config/opencode/agent/snv-judge.md` (Linux/macOS) or the equivalent Windows path. Then point the `bash`-tool working directory at the cloned skill repo.

### Configure DeepSeek as the model backend

Edit `~/.config/opencode/opencode.json` (or the project-local `opencode.json`):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "deepseek": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "DeepSeek",
      "options": {
        "baseURL": "https://api.deepseek.com/v1"
      },
      "models": {
        "deepseek-chat":     { "name": "DeepSeek-V3" },
        "deepseek-reasoner": { "name": "DeepSeek-R1" }
      }
    }
  }
}
```

Set the API key:

```bash
export DEEPSEEK_API_KEY="sk-..."
# Also expose it for the LLM clinical-report backend in this skill:
export LLM_API_KEY="$DEEPSEEK_API_KEY"
export LLM_BASE_URL="https://api.deepseek.com/v1"
export LLM_MODEL="deepseek-chat"
```

Run opencode and select the DeepSeek model:

```bash
opencode
# /model deepseek/deepseek-chat
# Then: "interpret BRCA1 R1699W and write a clinical report in Chinese"
```

---

## Use with any other agent (manual / programmatic)

The skill is just Python — call it directly:

```python
import sys, os
sys.path.insert(0, "/path/to/snv-judge-skill/scripts")

from predict import (
    load_default_artifacts, resolve_protein_variant,
    predict_variant, fetch_clinvar_classification,
    print_shap_summary, generate_clinical_report,
)

artifacts = load_default_artifacts()         # auto-finds bundled models/
coords    = resolve_protein_variant("TP53", "R175H")
result    = predict_variant(coords["chrom"], coords["pos"],
                            coords["ref"],  coords["alt"],
                            artifacts=artifacts)

print_shap_summary(result)

# DeepSeek report
report = generate_clinical_report(
    result,
    api_key  = os.environ["LLM_API_KEY"],
    base_url = "https://api.deepseek.com/v1",
    model    = "deepseek-chat",
    template = "chinese",
)
print(report)
```

---

## Limitations

- **Missense SNVs only** — do not pass synonymous, intronic, splice, or frameshift variants
- **GRCh38 only** — liftover hg19 coordinates first
- **MYH7** is the weakest gene in LOGO-CV (AUROC 0.79, gain-of-function mechanism); flag predictions on MYH7 as lower confidence
- **Computational evidence only** (ACMG PP3 / BP4) — not a clinical diagnostic

See [references/acmg-criteria.md](references/acmg-criteria.md) and [references/troubleshooting.md](references/troubleshooting.md) for details.

---

## Citation

Zhou Jianuo (周嘉诺). *SNV-judge: An Ensemble Learning Framework for Pathogenicity Prediction of Single Nucleotide Variants with LLM-driven Clinical Reporting.* Undergraduate Thesis, Southeast University, 2026.

## License

MIT. Component scoring tools have their own licenses (AlphaMissense CC-BY 4.0; CADD non-commercial).
