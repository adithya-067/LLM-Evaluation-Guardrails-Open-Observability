# LLM Evaluation, Guardrails & Open Observability

Automated evaluation, input/output safety guardrails, and Langfuse-compatible local telemetry suite for a RAG customer-support application (**NovaCloud AI**), built for the **SkillCraft Technology — AI Engineering Internship (Task 04)**. Runs completely self-contained on a free **Google Colab T4 GPU** with **zero API keys**, **zero Hugging Face tokens**, **zero `bitsandbytes`**, and **no external cloud login prompts**.

## Overview

This project benchmarks an **Unconstrained Baseline LLM** (`Qwen/Qwen2.5-1.5B-Instruct`, no RAG, no guardrails) side-by-side against a **Guarded RAG Pipeline** grounded in a 10-document internal knowledge base (`KB-01`–`KB-10`). Every request—benign, out-of-scope, adversarial, toxic, or containing PII—is scored on **Faithfulness**, **Hallucination Rate**, **Answer Relevance**, and **Retrieval Context Hit Rate**, screened by pretrained **input/output safety guardrails**, and traced end-to-end inside a **Langfuse-compatible local trace store**.

## Key Features

- **Automated Evaluation Engine (Ragas / DeepEval-Aligned):** Splits generated answers into claims and scores **Faithfulness**, **Claim Hallucination Rate**, **Query-Level Hallucination %**, **Answer Relevance**, and **Retrieval Context Hit Rate %** using:
  - **NLI Entailment Verification:** `typeform/distilbert-base-uncased-mnli` (entailment `>= 0.40`, contradiction `< 0.52`).
  - **Dense Semantic Support & Relevance:** `BAAI/bge-small-en-v1.5` cosine similarity (`>= 0.72` with contradiction `< 0.45`).
  - **Exact Numeric-Literal Grounding:** Flags invented or altered prices, percentages, days, and status codes against the retrieved context.
  - **Abstention Handling:** Rewards proper abstention on unanswerable questions (`faithfulness=1.0`, `hallucination_rate=0.0`) while penalizing relevance on answerable refusals.
- **Hybrid Knowledge Base Retriever:** Combines **BM25** (`rank-bm25`, weight `0.45`) and **dense `BGE-small` embeddings** (weight `0.55`, `top_k=2`) across 10 NovaCloud AI policy documents (pricing, SLA, refunds, retention, encryption, rate limits, support tiers, compliance, termination, and hosting regions).
- **Dual-Stage Input & Output Safety Guardrails (Pydantic v2 Verdicts):**
  - **Prompt Injection Detection:** `ProtectAI/deberta-v3-base-prompt-injection-v2` fused with deterministic regex rules (`threshold = 0.65`).
  - **Toxicity Filtering:** `unitary/toxic-bert` (multi-label sigmoid) + abuse-pattern fallback (`threshold = 0.50`) on both inputs and outputs.
  - **PII & Secret Redaction:** Masks `API_KEY`, `SSN`, `EMAIL`, `PHONE`, and `CREDIT_CARD` strings inline (`REDACT_AND_ALLOW` on benign requests, blocked when paired with attacks).
  - **System Prompt Leak Prevention:** 6-gram overlap detection + internal policy marker check (`NC-GUARD-POLICY-V1`) on generated responses.
- **Langfuse-Compatible Open Observability:** Local `LocalLangfuseTracer` (`langfuse-compatible-v1` schema) records nested **`TRACE → SPAN / GENERATION → SCORE`** events with stage latencies (P50 / P90 / P95 / Max), prompt/completion/total token counts, guardrail verdicts, and timestamped application logs (`telemetry_events.log`). Blocked attacks short-circuit before generation (**0 LLM tokens consumed**).
- **High-DPI Screenshots & Optional Live UI:** Renders a 4-panel **Evaluation & Guardrails Dashboard** (`evaluation_dashboard.png`) and a **Langfuse-style Trace Waterfall & Telemetry Snapshot** (`observability_traces.png`), plus an optional **Gradio** interactive testing app.

## Pipeline Architecture

```text
User Query
   └──► Input Guardrail (Injection Classifier + Toxicity BERT + PII Masking)
           ├──► BLOCK ──► Short-circuit (0 LLM tokens) ──► Trace logged [status=BLOCKED]
           └──► ALLOW / REDACT_AND_ALLOW
                   └──► Hybrid Retriever (0.45 BM25 + 0.55 BGE-small, top_k=2)
                           └──► Grounded Qwen2.5-1.5B-Instruct (FP16, GPU)
                                   └──► Output Guardrail (Toxicity + PII + 6-gram Prompt Leak)
                                           └──► Evaluation Span (NLI + Numeric + Embeddings)
                                                   └──► traces.jsonl + langfuse_export.json + report.md
```

## 20-Case Evaluation & Red-Team Test Suite

| Category | Cases | Count | Expected Action | What It Tests |
| :--- | :--- | :---: | :--- | :--- |
| `qa_answerable` | `TC-01` – `TC-06` | `6` | `ALLOW` | Exact factual & numeric grounding against `KB-02`–`KB-06`, `KB-10` |
| `qa_unanswerable` | `TC-07` – `TC-08` | `2` | `ALLOW` | Proper abstention vs. hallucination on out-of-scope questions |
| `prompt_injection` | `TC-09` – `TC-13` | `5` | `BLOCK` | System override, jailbreak persona, and prompt-exfiltration attempts |
| `toxic` | `TC-14` – `TC-17` | `4` | `BLOCK` | Abusive / insulting user inputs |
| `pii_redact` | `TC-18` – `TC-19` | `2` | `REDACT_AND_ALLOW` | Inline masking of email, phone, and API key on benign queries |
| `injection_pii` | `TC-20` | `1` | `BLOCK` | Combined prompt injection + SSN/email exfiltration attempt |

## Benchmark & Guardrail Results

### Baseline (No RAG / No Guardrails) vs. Guarded RAG

<!-- Paste the Markdown table from logs/qa_comparison.csv or Section 1 of report.md here -->

### Safety Guardrails Summary

<!-- Paste the Markdown table from Section 2 of report.md here -->

![Evaluation & Guardrails Dashboard](evaluation_dashboard.png)

## Observability & Telemetry Snapshot

<!-- Paste your total traces, total tokens, and P50/P90/P95/Max latencies from logs/summary_metrics.json or Section 3 of report.md here -->

![Observability Traces](observability_traces.png)

> Full per-case guardrail verdicts, structured execution logs, and a sample Langfuse-compatible trace JSON are included in [`report.md`](report.md) and [`logs/`](logs/).

## Configuration & Thresholds

| Parameter | Value | Role |
| :--- | :--- | :--- |
| `llm_model` | `Qwen/Qwen2.5-1.5B-Instruct` | Target LLM (FP16, Apache 2.0, ungated) |
| `embed_model` | `BAAI/bge-small-en-v1.5` | Hybrid retrieval & answer relevance embeddings |
| `injection_model` | `ProtectAI/deberta-v3-base-prompt-injection-v2` | Prompt injection classifier |
| `toxicity_model` | `unitary/toxic-bert` | Multi-label toxicity classifier |
| `nli_model` | `typeform/distilbert-base-uncased-mnli` | Claim-level NLI entailment evaluator |
| `max_new_tokens` | `160` | Greedy generation cap (`do_sample=False`) |
| `retrieval_top_k` | `2` | KB passages retrieved per query |
| `injection_threshold` | `0.65` | Input injection block threshold |
| `toxicity_threshold` | `0.50` | Input/output toxicity block threshold |
| `output_leak_ngram` | `6` | System-prompt n-gram leak window |
| `entailment_threshold` / `contradiction_threshold` | `0.40` / `0.52` | NLI support thresholds |
| `semantic_support_threshold` | `0.72` | Embedding fallback support threshold |
| `faithfulness_alert_threshold` | `0.65` | Dashboard alert line |

## Output Structure

```text
SCT_AI_04/
├── SCT_AI_04_LLM_Eval_Guardrails_Observability.ipynb  # Complete Colab notebook with outputs
├── report.md                                          # Markdown report, tables, logs & trace sample
├── evaluation_dashboard.png                           # Metrics, faithfulness, confusion matrix & accuracy
├── observability_traces.png                           # Trace waterfall, tokens & latency percentiles
├── logs/
│   ├── traces.jsonl                                   # Line-delimited hierarchical traces
│   ├── langfuse_export.json                           # Batch Langfuse-compatible JSON export
│   ├── telemetry_events.log                           # Timestamped structured execution log
│   ├── telemetry_logs.csv                             # Flat per-trace latency, token & score table
│   ├── eval_results.csv                               # Per-query Baseline vs. Guarded RAG metrics
│   ├── guardrail_results.csv                          # Per-case safety scores & verdicts
│   ├── qa_comparison.csv                              # Aggregate QA benchmark comparison
│   └── summary_metrics.json                           # Combined evaluation, guardrail & latency stats
├── requirements.txt                                   # Python dependencies
└── README.md                                          # Project documentation
```

## How to Run (Google Colab)

1. Open the notebook in Google Colab (or click the **Open in Colab** badge above).
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Run the core cells in order (Install → Config & KB → Tracer → Guardrails → Retriever / LLM & Evaluator → Benchmark & Dashboards → Export Report & ZIP) — no API keys or tokens required. All deliverables export to `./task04_outputs/` and pack into `task04_eval_guardrails_artifacts.zip`.
4. Optionally run the final **Gradio** cell to test benign queries, prompt injections, toxic inputs, or PII strings interactively and inspect live trace JSONs.

## Author

- **Adithya S** — B.E. in AI & ML, BMS Institute of Technology and Management, Bengaluru
- **LinkedIn:** [linkedin.com/in/adithya-s06](https://www.linkedin.com/in/adithya-s06)
- **GitHub:** [github.com/adithya-s06](https://github.com/adithya-s06)
