# AI Governance & Risk Assessment Memo: Scaling Contact Center Copilot
*Disclaimer: All memos, organizations (e.g., Siam Horizon Bank), and scenarios in this portfolio are synthetic/fictional, created solely for educational and architectural demonstration.*
**To:** Steering Committee — Retail Banking Operations, Risk & IT (Siam Horizon Bank, Bangkok)  
**From:** Digital Transformation & AI Governance Advisory (Concept Artifact)  
**Date:** December 2026  
**Status:** Recommendation — *Approve Phased Scale with Mandatory Guardrails*  
**Portfolio Ref:** `KHaynes18/badt-governance-analytics-portfolio` | Artifact 01  

---

## 1. Executive Summary

Following a 90-day pilot in the Bangkok Retail Contact Center, Siam Horizon Bank proposes expanding its AI assistant from **15% to 100% of Tier-1 support agents** (handling credit card, mobile banking, and PromptPay inquiries). While the pilot reduced average handle time by **18%**, testing showed two risks: inconsistent handling of sensitive customer data and occasional inaccurate answers on fee-waiver questions.

**Recommendation:** **Do not deploy an autonomous AI agent directly to customers.** Approve a phased rollout as an **internal Agent-Assist Copilot** only, conditioned on completing the governance controls and Go/No-Go gates below.

---

## 2. AI Workloads & Risk Classification Matrix

Using standard AI workload categories, each proposed feature is tiered by data sensitivity, model type, and required human oversight:

| Sub-Feature | AI Workload / Type | Data Sensitivity | Risk Tier | Human-in-the-Loop Requirement |
| :--- | :--- | :--- | :--- | :--- |
| **Internal Policy & FAQ Search** | Generative AI (**SLM** — topic-specific, lower cost) | Internal / Public | **Low** | Agent verifies cited policy link before quoting |
| **Call Transcription & Summaries** | **Speech** (speech-to-text) + **GenAI** summarization | Confidential (Redacted **PII**) | **Medium** | Mandatory agent review and sign-off before saving to CRM |
| **Sentiment & Key-Topic Tagging** | **NLP** (Text Classification / Sentiment Analysis) | Confidential (Redacted **PII**) | **Medium** | QA team reviews flagged negative-tone calls weekly |
| **ID & Form Digitization** | **Information Extraction** (**OCR** on unstructured docs) | Restricted / Personal | **High** | Automated extraction paired with manual agent check on mismatches |
| **Drafting Fee-Waiver Replies** | Generative AI (**LLM** — broad generalization) | Restricted / Financial | **High** | Agent must edit/approve; AI cannot issue credits |
| **Autonomous Customer Replies** | **AI Agent** (LLM + Instructions + Tools) | Restricted / Financial | **Critical** | **Out of Scope (Prohibited)** — Deferred pending risk audit |

*Note on model choice:* Rather than paying **LLM** costs for every task, internal policy lookups should use a smaller, topic-specific **SLM** (Small Language Model) where possible, reserving **LLMs** for complex summarization and drafting.

---

## 3. Responsible AI Guardrails (Assessed from Conception)

Content filters alone are not enough—risk must be assessed from the start. Controls are organized around the **six principles of Responsible AI**:

* **Privacy and Security:** Automatically redact **PII** (Personally Identifiable Information—National IDs, account numbers, OTPs) before text or speech transcripts reach the AI model. Prohibit third-party vendors from training external models on bank data.
* **Reliability and Safety:** If the system cannot verify a fee-waiver or dispute rule in the official policy hub, it suppresses the draft and instructs the agent to check the manual directly.
* **Fairness:** Audit a weekly sample of Thai and English transcripts (including **NLP sentiment analysis** tags) to ensure fee-waiver drafts do not treat customer segments differently.
* **Inclusiveness:** Validate **Speech Recognition (speech-to-text)** and **Text-to-Speech** workflows across regional Thai accents and English callers so no customer group experiences higher error rates.
* **Transparency:** Clearly label AI-generated call summaries and draft replies inside the agent desktop so staff know when they are reviewing machine output.
* **Accountability:** Name the *Head of Retail Contact Center Operations* (not IT) as the daily Process Owner responsible for exception handling and approving **AI Agent** tool permissions.

---

## 4. Go / No-Go Approval Gates (Pre-Scale Checklist)

Phase 2 expansion from 15% to 100% agent rollout is blocked until all five gates are signed off:

- [ ] **Gate 1 — PII Redaction:** Automated **PII** masking validated against synthetic Thai/English transcripts prior to production.
- [ ] **Gate 2 — Model Right-Sizing:** Confirm **SLM vs. LLM** routing so simple FAQ lookups do not incur unnecessary LLM cost.
- [ ] **Gate 3 — OCR & Speech Accuracy:** Verify **Speech-to-Text** transcription and **OCR** form extraction accuracy on real-world noisy calls and mobile uploads.
- [ ] **Gate 4 — Training Sign-Off:** ≥95% of pilot agents complete a 2-hour workshop covering when to override AI outputs and how to flag bad answers.
- [ ] **Gate 5 — Executive Charter:** Written sign-off from Legal/Compliance, Information Security, and Retail Operations confirming no autonomous **AI Agent** actions are enabled.

---

## 5. Key Takeaway & AIT MSc BADT Alignment

Scaling AI in Thai banking is an **operating-model, data-boundary, and Responsible AI problem**—not just a software upgrade. This memo applies foundational AI workload concepts (Generative AI, Agents, NLP, Speech, and Information Extraction) to a real governance decision.

* **Program Alignment:** *The Business of Frontier Technologies*, *Global Data Management*, and *Responsible & Sustainable Management Decision-Making* (AIT School of Management — MSc in Business Analytics and Digital Transformation).
