# 5-Fuse Triage

Emergency financial triage for SMEs. Use the 5-Fuse framework to identify the shortest fuse, assign Fuse Scores, and act before the crisis detonates.

## Use It Now

1. Read the framework article: [Medium article](https://medium.com/@LakshmiNarayana_U/your-business-has-five-fuses-do-you-know-which-one-is-burning-0d0da7d53048) or [free friend link](https://medium.com/@LakshmiNarayana_U/your-business-has-five-fuses-do-you-know-which-one-is-burning-0d0da7d53048?sk=ea373c119faf91cd92f3512e0aaa939e)
2. Install the skill: [`cfo-triage-lite.skill`](./cfo-triage-lite.skill)
3. Run the 5-question triage: use the skill directly or read [`skill/SKILL.md`](./skill/SKILL.md)

The framework classifies business distress across five crisis types:

| Fuse | Crisis Type | What It Measures |
|------|-------------|------------------|
| **1** | **Liquidity** | Cash runway against near-term obligations |
| **2** | **Solvency** | Debt service pressure against operating cash flow |
| **3** | **Revenue Cliff** | Customer concentration and imminent revenue loss |
| **4** | **Receivables** | Cash trapped in overdue invoices |
| **5** | **Profitability** | Margin erosion despite ongoing revenue |

The shortest fuse gets handled first. Each output is designed to identify the active fuse, assign a Fuse Score, isolate The One Thing, and sequence actions across this week, this month, and this quarter.

![5-Fuse Triage infographic](./assets/5-fuse-infographic.svg)

## What You Can Use Here

- [`cfo-triage-lite.skill`](./cfo-triage-lite.skill): Packaged one-click install for Claude users
- [`skill/SKILL.md`](./skill/SKILL.md): Readable source version of the skill
- [`skill/references/triage-playbooks-lite.md`](./skill/references/triage-playbooks-lite.md): All five triage playbooks

## Repository Layout

```text
5-fuse-triage/
├── README.md
├── LICENSE
├── assets/
│   └── 5-fuse-infographic.svg
├── cfo-triage-lite.skill
└── skill/
│   ├── SKILL.md
│   └── references/
│       └── triage-playbooks-lite.md
```

## Who This Is For

- Founders facing a cash, debt, revenue, receivables, or margin crisis
- Advisors who need a reusable triage framework for SME distress
- Operators who want a fast first-pass diagnosis before deeper financial work

## Community Edition Scope

This repository contains the free triage layer. It helps identify the shortest fuse, define The One Thing, and sequence actions across the next 90 days.

It does not include the full DB Health Score, The One Number, or DB Fiscal Architecture engagement.

## License

Released under the [MIT License](./LICENSE). Framework names remain protected as described in the trademark notice.
