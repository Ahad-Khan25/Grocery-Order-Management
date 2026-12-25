# KiryanaAI — Multimodal WhatsApp Wholesale & Retail Order Agent

> Autonomous conversational order desk, inventory pricing engine, and customer credit-risk guardrail platform built for high-volume wholesale and kiryana merchants.

---

## Problem & Solution

Regional wholesale and grocery merchants receive hundreds of daily orders over WhatsApp as mixed **English/Roman Urdu text**, **voice notes**, and **photos of handwritten paper lists**, while manually tracking customer credit (*khata*) limits and ambiguous brand SKUs.

**KiryanaAI** automates the full order-to-invoice lifecycle behind deterministic business guardrails:
- **Stage-0 Identity & Carrier Gate:** Enforces E.164 carrier validation and active WhatsApp session checks with per-customer chat/invoice isolation.
- **Multimodal Ingestion:** Processes text messages, single-thread speech-to-text audio notes, and handwritten/printed order photos via `RapidOCR` + vision LLM fallback (`Qwen` / `Gemini`).
- **Deterministic SKU & Credit Guardrails:** Resolves brand ambiguities interactively, enforces live stock & pricing from the database (zero hardcoded catalog data), blocks or flags orders exceeding customer credit limits for owner approval, and exports commercial itemized PDF invoices.

---

## Architecture

```mermaid
flowchart LR
    WA(["WhatsApp Input<br/>Text · Voice · Photo"]) --> Gate{"Stage-0 E.164 &<br/>Session Gate"}
    Gate -->|"Verified"| MM["Multimodal Extractor<br/>RapidOCR / Vision + STT + LLM"]
    MM --> Match["Live Catalog SKU Matcher<br/>& Ambiguity Resolver"]
    Match --> Risk{"Deterministic Stock &<br/>Credit-Limit Guard"}
    Risk -->|"Within Policy"| Confirm["Order Commit + Itemized<br/>Receipt & PDF Invoice"]
    Risk -->|"Exceeds Credit / Flagged"| HITL["Owner Split-Screen<br/>Approval Console"] --> Confirm
    Confirm --> DB[("SQLite + Optional<br/>Supabase Cloud Mirror")]
```

---

## AI, Multimodal & Guardrail Engineering

- **Vision & OCR Pipeline:** Combines `RapidOCR` with high-accuracy vision-LLM fallback so noisy camera photos do not short-circuit on low-confidence OCR tokens.
- **Zero-Hardcode Integrity Audit (`tool/no_hardcode_check.py`):** Automated static verifier ensuring all SKUs, prices, and customer ledgers come strictly from live database state.
- **Human-in-the-Loop Owner Desk (`web/`):** Split-screen operator console providing per-customer conversation history, instant catalog item creation, credit exposure breakdown, and 1-click owner approval/rejection.

---

## Quickstart

```bash
git clone https://github.com/Ahad-Khan25/Grocery-Order-Management.git
cd Grocery-Order-Management
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

# Launch the server & operator console at http://localhost:8000
python server.py
```

### Run Integrity Audit & Automated Tests

```bash
python tool/no_hardcode_check.py
pytest -q
```

## License

Released under the [MIT License](./LICENSE).
