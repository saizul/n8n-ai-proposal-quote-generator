# AI Proposal & Quote Generator

Four connected n8n workflows turn a messy client brief or RFQ into a client-ready proposal. AI extracts the requirements, a code-driven rate card prices every feature (the AI never does the maths), and a writer workflow adds the cover letter, approach, timeline, payment milestones, terms and a three-email follow-up sequence. The result opens as a printable proposal in its own web UI.

**Live web UI:** https://n8n.saizul.com/webhook/proposal-generator  
**n8n form version:** https://n8n.saizul.com/form/demo-proposal-generator  
**Case study:** https://saizul.com/project/?id=ai-proposal-generator

![Generated proposal: total, timeline, effort, deadline check, cover letter and approach](screenshots/ui-proposal.webp)

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Agencies, freelancers and software teams lose days writing proposals: reading long client emails, guessing hours, building a price table in a spreadsheet and rewriting the same terms. Estimates change from person to person, and many leads go cold because the proposal or the follow-up arrives too late.

## Architecture

```mermaid
flowchart LR
  S0["Brief / RFQ in<br/><small>email · form · CRM</small>"]
  S1["SW1 · Requirement extractor<br/><small>AI · features + size</small>"]
  S2["SW2 · Estimator<br/><small>rate card + totals in code</small>"]
  S3["Scope writer<br/><small>AI · deliverables, risks</small>"]
  S4["SW3 · Proposal writer<br/><small>AI · letter, approach, follow-ups</small>"]
  S5["Money guard<br/><small>AI prices stripped</small>"]
  S6["Printable proposal<br/><small>PDF · Google Docs</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
  classDef ai fill:#eef0ff,stroke:#5e5ce6
  class S1 ai
  class S3 ai
  class S4 ai
```

One main workflow has **three entry points** that share the same three sub-workflows:

| Entry point | URL | Returns |
|---|---|---|
| Custom web UI | `GET /webhook/proposal-generator` | HTML page (in `ui/index.html`), served by a Respond to Webhook node |
| JSON API | `POST /webhook/proposal-generator-api` | JSON used by the web UI (CORS enabled, errors returned as `{ok:false,error}`) |
| n8n form | `/form/demo-proposal-generator` | Server-rendered result page |

## Workflows (4)

| File | Workflow | What it does |
|---|---|---|
| `workflows/sub-1-requirement-extractor-ai.json` | CS-P · Proposal · 1 Requirement extractor (AI) | Free LLM turns the brief into objectives, features mapped to rate-card categories with size S, M or L, integrations, deadline, budget mentioned, assumptions and open questions. Code validates every category, size and date. |
| `workflows/sub-2-estimator-rate-card-in-code-ai-scope.json` | CS-P · Proposal · 2 Estimator (rate card in code + AI scope) | All numbers come from code: hours per category and size, discovery, QA (15%), project management (10%), deployment, contingency (10% plus 2% per large feature), rush multiplier, rounding, phase plan, payment milestones and a deadline check. The free LLM only writes deliverables, risks, assumptions and out-of-scope items. |
| `workflows/sub-3-proposal-follow-up-writer-ai.json` | CS-P · Proposal · 3 Proposal + follow-up writer (AI) | Free LLM writes the cover letter, executive summary, approach, next step, a day 2, 5 and 10 follow-up sequence and a discovery-call agenda in English or Bangla. Code strips any money figure from the AI text and adds fixed terms. |
| `workflows/main-ai-proposal-quote-generator.json` | CASE P · AI Proposal & Quote Generator (public demo · main) | Serves the proposal generator UI, the n8n form and a JSON API from one workflow. Validates the brief, currency and hourly rate, applies rate limits, calls the three sub-workflows and returns errors as JSON. |

### Workflow canvases

**Main n8n workflow: web UI, form and JSON API entry points sharing three sub-workflows, with error routing**

![Main n8n workflow: web UI, form and JSON API entry points sharing three sub-workflows, with error routing](screenshots/workflow-main.webp)

**Sub-workflow 1: requirement extractor with validation**

![Sub-workflow 1: requirement extractor with validation](screenshots/workflow-sw1-requirements.webp)

**Sub-workflow 2: estimator, rate card and totals in code, AI scope text**

![Sub-workflow 2: estimator, rate card and totals in code, AI scope text](screenshots/workflow-sw2-estimator.webp)

**Sub-workflow 3: proposal and follow-up writer with money guard**

![Sub-workflow 3: proposal and follow-up writer with money guard](screenshots/workflow-sw3-writer.webp)

### More screenshots

**Priced scope table from the code-driven rate card, Gantt timeline and payment milestones**

![Priced scope table from the code-driven rate card, Gantt timeline and payment milestones](screenshots/ui-pricing-timeline.webp)

**Follow-up email sequence (day 2, 5 and 10) ready to copy**

![Follow-up email sequence (day 2, 5 and 10) ready to copy](screenshots/ui-followups.webp)

**The web UI while the four connected workflows run**

![The web UI while the four connected workflows run](screenshots/ui-running.webp)

## Try the demo

1. Open the proposal generator and press Load sample (a fictional organic grocery shop in Dhaka), or paste a fictional brief.
2. Pick BDT or USD and set your own sample hourly rate, then press Generate proposal.
3. Read the priced scope table, Gantt timeline, milestones and follow-up emails, then use Print / save as PDF.

## What it changes

- A first proposal draft in about a minute instead of a day
- The same rate card and rules for every estimate, so prices are consistent and explainable
- The AI never invents a price: every total is calculated in code
- Follow-up emails are ready the moment the proposal is sent
- In production: briefs arrive from email or the CRM, the proposal is saved to Google Docs or PDF, and follow-ups are scheduled in Gmail or the CRM

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: Groq `openai/gpt-oss-120b` and `openai/gpt-oss-20b`, with OpenRouter `:free` NVIDIA Nemotron as the automatic fallback.
2. Import the JSON files from `workflows/`, sub-workflows first, main last:
   - `workflows/sub-1-requirement-extractor-ai.json` — CS-P · Proposal · 1 Requirement extractor (AI)
   - `workflows/sub-2-estimator-rate-card-in-code-ai-scope.json` — CS-P · Proposal · 2 Estimator (rate card in code + AI scope)
   - `workflows/sub-3-proposal-follow-up-writer-ai.json` — CS-P · Proposal · 3 Proposal + follow-up writer (AI)
   - `workflows/main-ai-proposal-quote-generator.json` — CASE P · AI Proposal & Quote Generator (public demo · main)
3. Open every HTTP Request node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. In the *Serve custom UI (HTML)* node, change the API URL inside the HTML to your own `/webhook/...-api` address (or regenerate it from `generator/`).
6. Publish the sub-workflows, then the main workflow, and open the webhook URL in a browser.

`generator/` holds the Python that builds every workflow JSON and the web UI (`SZ_OUT=out python3 projects_b.py`). Every public entry point has an hourly and daily rate limit and validates its input. All sample data is fictional.

## FAQ

**Are the prices in the demo real?**  
No. The demo uses a sample rate card and a sample hourly rate (BDT 1,500 or USD 15) that you can change. In production the rate card is your own, kept in the workflow or a Google Sheet.

**Does the AI decide the price?**  
No. The AI only extracts features and writes text. Hours, totals, contingency, milestones and the timeline are calculated in code, and any amount the AI writes is removed.

**Can it write the proposal in Bangla?**  
Yes. Choose Bangla and the cover letter, summary, approach and follow-up emails are written in Bengali script. The pricing table stays the same.

**Can the proposal go to Google Docs or PDF automatically?**  
Yes. The production version fills a Google Docs template or renders a PDF and attaches it to the CRM deal, then schedules the follow-up emails.

**Why does the estimate change a little between runs?**  
The free AI model can split the same brief into slightly different features. With your own rate card, a stronger model and a review step, the extraction becomes stable.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real systems? https://saizul.com/ai-automation-services/ · https://saizul.com/contact/

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
