# 5-Fuse Triage

Emergency financial triage for SMEs. Free, open, and built around the 5-Fuse framework from Directing Business Consulting & Advisory.

The framework classifies business distress across five crisis types:

| Fuse | Crisis Type | What It Measures |
|------|-------------|------------------|
| **1** | **Liquidity** | Cash runway against near-term obligations |
| **2** | **Solvency** | Debt service pressure against operating cash flow |
| **3** | **Revenue Cliff** | Customer concentration and imminent revenue loss |
| **4** | **Receivables** | Cash trapped in overdue invoices |
| **5** | **Profitability** | Margin erosion despite ongoing revenue |

The shortest fuse gets handled first. Each output is designed to identify the active fuse, assign a Fuse Score, isolate The One Thing, and sequence actions across this week, this month, and this quarter.

## What’s In This Repo

- [`cfo-triage-lite.skill`](./cfo-triage-lite.skill): Packaged one-click install for Claude users
- [`skill/SKILL.md`](./skill/SKILL.md): Readable source version of the skill
- [`skill/references/triage-playbooks-lite.md`](./skill/references/triage-playbooks-lite.md): All five triage playbooks
- [`integration/AI-PRACTICE-COMPANION.md`](./integration/AI-PRACTICE-COMPANION.md): Guide for embedding 5-Fuse Triage into a chatbot or AI assistant

## Repository Layout

```text
5-fuse-triage/
├── README.md
├── LICENSE
├── cfo-triage-lite.skill
├── skill/
│   ├── SKILL.md
│   └── references/
│       └── triage-playbooks-lite.md
└── integration/
    └── AI-PRACTICE-COMPANION.md
```

## Who This Is For

- Founders or operators who need a fast crisis-triage lens
- Advisors who want a reusable 5-Fuse workflow
- Teams embedding financial triage into a chatbot, assistant, or intake flow

## Framework Context

Read the article introducing the model: [Your Business Has Five Fuses. Do You Know Which One Is Burning?](https://medium.com/@LakshmiNarayana_U)

The full advisory layer beyond triage includes the DB Health Score, The One Number, and DB Fiscal Architecture. This repository contains the community triage layer only.

## License

Released under the [MIT License](./LICENSE). Framework names remain protected as described in the trademark notice.
