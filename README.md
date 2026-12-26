# RevOps n8n Blueprints — Free 3-Workflow Starter Pack (FlowNode)

Import-ready, schema-validated **n8n production workflows** wired to live compliance, logistics, and email deliverability APIs. Built by **Silent Directive LLC** for B2B RevOps teams and agencies.

Every JSON blueprint in this repository:
- Imports cleanly into n8n (`executionOrder: v1`, valid `nodes[]`, `connections{}`, `settings{}`)
- Contains on-canvas Sticky Note setup instructions and working JavaScript Code nodes (zero placeholder TODOs)
- Uses zero hardcoded secrets (all credentials read cleanly from `$env.*`)

## Included Free Starter Workflows (3)

| Workflow JSON | What It Automates | Live Endpoint |
| :--- | :--- | :--- |
| `01_gov_contractor_license_verifier.json` | Live .gov Contractor License Verifier & CRM Enricher | `https://api.deltaopsgroup.com/v1/contractor/verify` |
| `02_fmcsa_dot_carrier_vetting.json` | Live FMCSA USDOT Carrier Compliance Vetting | `https://api.deltaopsgroup.com/v1/fmcsa/carrier` |
| `03_dmarc_spf_deliverability_grader.json` | Live DMARC / SPF / DKIM Deliverability Grader | `https://sites.silentdirectivellc.com/dmarc/api/audit` |

## 60-Second Install

1. Download or clone this repository:
   ```bash
   git clone https://github.com/silentdirectivellc-hub/revops-n8n-blueprints.git
   ```
2. In n8n, open a new workflow -> click `...` -> **Import from File** -> pick any file inside `workflows/`.
3. Set the required environment variables in n8n (see each workflow's green **Setup Notes** sticky note):
   - `VERIFYGOV_API_KEY` (optional for free-tier lookups at `https://api.deltaopsgroup.com`)
   - `SLACK_WEBHOOK_URL` / `DISCORD_WEBHOOK_URL` / `HUBSPOT_ACCESS_TOKEN`
4. Run one manual test execution before toggling the workflow active.

## Live Public Endpoints Used

- **VerifyGov US `.gov` Compliance API:** `https://api.deltaopsgroup.com/v1/contractor/verify` & `/v1/fmcsa/carrier` (OpenAPI: `https://api.deltaopsgroup.com/openapi.json`)
- **DMARC Stack Audit Deliverability API:** `https://sites.silentdirectivellc.com/dmarc/api/audit?domain=stripe.com`
- **AEOPulse AI-Search & `llms.txt` Auditor:** `https://sites.silentdirectivellc.com/aeopulse/`

---

## Want All 15 Production RevOps Workflows? ($79 One-Time)

The **FlowNode RevOps 15-Workflow Commercial Pack** (`$79` one-time, never rebills, commercial agency license included) adds 12 additional production workflows:

- **SEC Form D Fresh Funding Alert Pipeline** — Poll SEC EDGAR EFTS Form D private placement filings daily, deduplicate by accession ID, filter fresh institutional raises, and push warm funding alerts to Slack and HubSpot.
- **Shopify Storefront Tech-Stack & App Watcher** — Fingerprint target Shopify storefronts daily for Klaviyo, Gorgias, Recharge, Attentive, Yotpo, and Triple Whale scripts, detect app additions/removals, and dispatch Slack signals.
- **Competitor SaaS Pricing-Page Diff Watcher** — Monitor competitor SaaS pricing pages every 6 hours, extract normalized price tokens ($xx/mo, annual tiers), compare fingerprints against prior snapshot, and alert Slack on pricing changes.
- **Greenhouse & Lever ATS Hiring-Spike Monitor** — Query public Greenhouse and Lever job board JSON APIs for target accounts, detect hiring spikes in RevOps, Sales, or Engineering, and push ABM intent alerts to Slack and HubSpot.
- **Google News RSS Buying-Intent Sniper** — Read Google News RSS feeds for expansion, acquisition, and leadership-change triggers, score commercial buying intent deterministically without LLM tokens, and dispatch top hits to Telegram.
- **Municipal Code-Violation Commercial Lead Monitor** — Poll municipal open code-violation records via VerifyGov API, filter active commercial roof/HVAC/structural citations, deduplicate case IDs, and push prioritized alerts to Slack.
- **llms.txt & AI-Search AEO Drift Monitor** — Audit target client domains via live AEOPulse API for /llms.txt regressions, accidental GPTBot/ClaudeBot/PerplexityBot blocks in robots.txt, and JSON-LD schema drops, then alert Slack.
- **Daily .gov Compliance Delta Router** — Stream daily state .gov license revocations, expirations, and newly issued contractor licenses via VerifyGov /v1/gov/deltas and route risk vs prospecting queues.
- **HubSpot Inbound Lead Enricher (DMARC + AEO Score)** — Enrich new HubSpot work-email leads with live email deliverability (MX/DMARC/SPF) and AI-search AEO readiness scores, write custom properties back to HubSpot, and route high-gap prospects.
- **Multi-Channel RevOps Alert Router (Slack / Discord / Telegram)** — Unified webhook event bus that normalizes severity (P0/P1/P2), deduplicates noisy storms in a 15-minute cooldown window, and routes critical alerts across Slack, Discord, and Telegram.
- **Agency Client Onboarding Preflight (Gov + DMARC + AEO)** — Run a unified 3-pillar onboarding audit for every new agency client: VerifyGov license standing, DMARC/SPF email deliverability, and AEOPulse AI-search citation readiness, then compile a Markdown kickoff brief.
- **Nightly Client Portfolio Health Digest (DMARC + AEO)** — Audit a portfolio of agency client domains every morning across DMARC deliverability and AI-search AEO readiness, aggregate red-flag regressions into a single clean executive digest, and post to Slack and Telegram.

**Get the Full 15-Workflow Pack ($79 one-time):** [Instant Silent Directive LLC B2B Checkout — $79 One-Time](https://buy.stripe.com/28EaEZalQetY8Yx9QTffy1p) (`https://buy.stripe.com/28EaEZalQetY8Yx9QTffy1p`)

Questions or custom agency blueprints: `silentdirectivellc@gmail.com`
