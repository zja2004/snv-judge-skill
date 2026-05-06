---
name: snv-judge
description: Predict the pathogenicity of a human missense single nucleotide variant (SNV) using SNV-judge v5 — a stacking ensemble (XGBoost + LightGBM + Isotonic calibration) trained on 2,000 ClinVar variants. Returns a calibrated probability (0–1), ACMG 5-tier classification (P / LP / VUS / LB / B), per-feature SHAP contributions, and optionally a full LLM-generated ACMG-style clinical interpretation report (Chinese / English / summary). Use this skill whenever a user asks to classify, score, interpret, or generate a clinical report for a genetic variant. Supports any OpenAI-compatible LLM (DeepSeek, Moonshot/Kimi, Alibaba DashScope/Qwen, OpenAI, etc.) for the report layer.
---

# SNV-judge — Variant Pathogenicity Prediction Skill

## Overview

SNV-judge v5 is a stacking ensemble (XGBoost + LightGBM + Isotonic calibration) trained on **2,000 ClinVar missense variants** across 547 genes. It fuses 8 features from free public APIs (Ensembl VEP, gnomAD) plus optional genome-foundation-model scores (Evo2-40B, Genos-10B).

**Key metrics**: 5-fold CV AUROC = 0.9679 · Independent test AUROC = 0.9547 · F1 = 0.8946 · Brier = 0.0685.

**No API keys required for basic prediction.** Evo2 / Genos are imputed from training medians when unavailable. Clinical-report generation requires any OpenAI-compatible LLM key.

This skill bundles its own model artifacts under `models/` — no separate download needed.

---

## Decision Tree: Which function to call

```
User request
├── Single variant (chrom/pos/ref/alt OR gene + protein change)
│   └── predict_variant()  →  print_shap_summary()
│
├── User gives gene name + amino-acid change (e.g. "TP53 R175H")
│   └── resolve_protein_variant()  →  predict_variant()
│
├── Multiple variants
│   └── loop predict_variant()  →  collect into a table
│
├── VCF file
│   └── predict_vcf()  →  saves CSV automatically
│
├── User asks WHY a variant scored high/low
│   └── predict_variant()  →  print_shap_summary()  →  explain top drivers
│
├── User wants ClinVar ground-truth alongside prediction
│   └── predict_variant()  +  fetch_clinvar_classification()
│
└── User wants a clinical report / interpretation document
    ├── Has LLM API key?
    │   ├── Yes → predict_variant()  →  generate_clinical_report()
    │   │         template: "chinese" | "english" | "summary"
    │   └── No  → predict_variant()  →  print_shap_summary()
    │             tell user to set LLM_API_KEY / LLM_BASE_URL / LLM_MODEL
    └── Real-time streaming (UI)
        └── generate_clinical_report(..., stream=True)  → iterate chunks
```

---

## Setup (run once per session)

```python
import sys
from pathlib import Path

# Add the skill's scripts/ dir to sys.path so we can import predict + kimi_report
SKILL_ROOT = Path(__file__).resolve().parent  # or hard-code the skill repo root
sys.path.insert(0, str(SKILL_ROOT / "scripts"))

from predict import (
    load_default_artifacts,        # loads bundled models/ — no path needed
    load_model_artifacts,          # explicit path version
    predict_variant,
    resolve_protein_variant,
    predict_vcf,
    fetch_clinvar_classification,
    generate_clinical_report,
    print_result,
    print_shap_summary,
)

# Load bundled v5 artifacts ONCE and reuse
artifacts = load_default_artifacts()
```

If `load_default_artifacts()` fails, see [references/troubleshooting.md](./references/troubleshooting.md#model-issues).

---

## Core Functions

### 1. Predict a single variant

```python
result = predict_variant(
    chrom="17",        # GRCh38, no "chr" prefix
    pos=7674220,       # 1-based
    ref="C",
    alt="T",
    artifacts=artifacts,
    genos_url=None,    # optional local Genos endpoint
)
print_shap_summary(result)
print_result(result)   # full formatted output
```

**Key result fields:**

| Field | Type | Description |
|---|---|---|
| `cal_prob` | float | Calibrated P(pathogenic), 0–1 |
| `acmg_class` | str | `Pathogenic` / `Likely Pathogenic` / `VUS` / `Likely Benign` / `Benign` |
| `acmg_confidence` | str | `High` / `Moderate` / `Low` |
| `shap_values` | list[float] | Per-feature SHAP contributions (log-odds) |
| `feature_labels` | list[str] | Feature names matching shap_values |
| `feature_vec` | list[float] | Actual feature values used |
| `top_shap_feature` | str | Feature with largest absolute SHAP |
| `genos_source` | str | `API` / `embedding` / `median_imputed` |
| `vep_scores` | dict | gene, transcript, hgvsp, consequence from VEP |

### 2. Gene + protein-change input

```python
coords = resolve_protein_variant("TP53", "R175H")
# coords = {"chrom": "17", "pos": 7674220, "ref": "C", "alt": "T", ...}
result = predict_variant(coords["chrom"], coords["pos"], coords["ref"], coords["alt"],
                          artifacts=artifacts)
```

### 3. Batch predict from VCF

```python
results = predict_vcf(
    vcf_path="variants.vcf",     # .vcf or .vcf.gz, GRCh38
    artifacts=artifacts,
    output_csv="results.csv",
    batch_size=50,                # VEP batch, max 200
)
```

### 4. Generate clinical report (LLM)

Supports **any OpenAI-compatible API**. Configure via environment variables or function arguments:

```bash
# Recommended: env vars (so the API key never leaks into Python source)
export LLM_API_KEY="sk-..."
export LLM_BASE_URL="https://api.deepseek.com/v1"   # or your provider
export LLM_MODEL="deepseek-chat"
```

```python
import os
report = generate_clinical_report(
    result,
    api_key=os.environ["LLM_API_KEY"],
    base_url=os.environ.get("LLM_BASE_URL", "https://api.deepseek.com/v1"),
    model=os.environ.get("LLM_MODEL", "deepseek-chat"),
    template="chinese",          # "chinese" | "english" | "summary"
    stream=False,                # True → Generator
)
print(report)
```

**Provider presets**:

| Provider | base_url | Example model |
|---|---|---|
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat`, `deepseek-reasoner` |
| Moonshot / Kimi | `https://api.moonshot.cn/v1` | `moonshot-v1-32k` |
| Alibaba DashScope | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o` |

**Templates**:

| template | Language | Length | Use when |
|---|---|---|---|
| `"chinese"` | 中文 | ~800 字, 6 sections | Default clinical report |
| `"english"` | English | ~800 words, 6 sections | International / publication |
| `"summary"` | 中文 | 3–5 sentences | Quick interpretation |

**Streaming** (for live UIs):

```python
for chunk in generate_clinical_report(result, api_key="sk-...", stream=True):
    print(chunk, end="", flush=True)
```

### 5. Fetch ClinVar ground truth

```python
cv = fetch_clinvar_classification("17", 7674220, "C", "T")
print(cv["clinical_significance"])  # e.g. "Pathogenic"
print(cv["review_status"])
print(cv["conditions"])
```

---

## Interpreting Results

### ACMG probability thresholds

| cal_prob | Classification |
|---|---|
| ≥ 0.90 | Pathogenic |
| 0.70–0.90 | Likely Pathogenic |
| 0.40–0.70 | VUS |
| 0.20–0.40 | Likely Benign |
| < 0.20 | Benign |

### SHAP

- **Positive SHAP** → feature pushes toward pathogenic
- **Negative SHAP** → feature pushes toward benign
- Values are in **log-odds space**, not probability space
- `genos_source = "median_imputed"` → Genos / Evo2 unavailable, marked with `*` in output

### Known limitations

- **MYH7 (cardiomyopathy)**: LOGO-CV AUROC = 0.79, lowest of 16 tested genes (gain-of-function mechanism). Flag as lower confidence.
- **Missense only**: trained on missense SNVs; do not use for synonymous, intronic, or frameshift.
- **GRCh38 only**: liftover hg19 first.
- **Not for clinical use**: provides PP3 / BP4 computational evidence only.

Full ACMG criteria: [references/acmg-criteria.md](./references/acmg-criteria.md).

---

## Complete example: predict + SHAP + DeepSeek report

```python
import os, sys
from pathlib import Path
SKILL_ROOT = Path("/path/to/snv-judge-skill")
sys.path.insert(0, str(SKILL_ROOT / "scripts"))

from predict import (
    load_default_artifacts, resolve_protein_variant, predict_variant,
    fetch_clinvar_classification, print_shap_summary, generate_clinical_report,
)

artifacts = load_default_artifacts()

coords = resolve_protein_variant("TP53", "R175H")
result = predict_variant(coords["chrom"], coords["pos"], coords["ref"], coords["alt"],
                          artifacts=artifacts)

cv = fetch_clinvar_classification(coords["chrom"], coords["pos"], coords["ref"], coords["alt"])

print(f"P(pathogenic) : {result['cal_prob']:.1%}")
print(f"ACMG class    : {result['acmg_class']}")
print(f"ClinVar       : {cv['clinical_significance']}")
print_shap_summary(result)

# DeepSeek clinical report
report = generate_clinical_report(
    result,
    api_key=os.environ["LLM_API_KEY"],
    base_url="https://api.deepseek.com/v1",
    model="deepseek-chat",
    template="chinese",
)
print(report)
```

---

## Reference Files

- [references/acmg-criteria.md](./references/acmg-criteria.md) — ACMG evidence criteria, per-tool thresholds (PP3 / BP4 / PM2 / BA1)
- [references/troubleshooting.md](./references/troubleshooting.md) — API errors, model loading failures, VCF parsing issues
