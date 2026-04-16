# 5-Fuse Triage

Emergency financial triage for SMEs. Use the 5-Fuse framework to identify the shortest fuse, assign Fuse Scores, and act before the crisis detonates.

<p align="center">
  <a href="https://medium.com/@LakshmiNarayana_U/your-business-has-five-fuses-do-you-know-which-one-is-burning-0d0da7d53048">
    <img alt="Read the article" src="https://img.shields.io/badge/Read%20the%20article-Medium-12100E?style=for-the-badge&logo=medium&logoColor=white">
  </a>
  <a href="./cfo-triage-lite.skill">
    <img alt="Install the skill" src="https://img.shields.io/badge/Install%20the%20skill-Claude%20Skill-CB6CE6?style=for-the-badge">
  </a>
  <a href="./skill/SKILL.md">
    <img alt="Open SKILL.md" src="https://img.shields.io/badge/Open-SKILL.md-0F766E?style=for-the-badge">
  </a>
</p>

## Use It Now

1. Read the framework article: [Medium article](https://medium.com/@LakshmiNarayana_U/your-business-has-five-fuses-do-you-know-which-one-is-burning-0d0da7d53048) or [free friend link](https://medium.com/@LakshmiNarayana_U/your-business-has-five-fuses-do-you-know-which-one-is-burning-0d0da7d53048?sk=ea373c119faf91cd92f3512e0aaa939e)
2. Install the skill: [`cfo-triage-lite.skill`](./cfo-triage-lite.skill)
3. Run the 5-question triage: use the skill directly or read [`skill/SKILL.md`](./skill/SKILL.md)

## Output Preview

```text
5-FUSE TRIAGE
Fuse 1: Liquidity = RED
Fuse 3: Revenue Cliff = RED
The One Thing: Collect the largest overdue receivable this week
This Week: Extend runway
This Month: Stabilise the at-risk client transition
This Quarter: Reduce client concentration
```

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

## Worked Example

- **Situation:** A Hyderabad services SME has 18 days of cash, fixed costs of ₹12L a month, one client contributing 42% of revenue is signaling a pause, and loan EMIs are still being serviced but tightening monthly flexibility.
- **Fuse Scores:** **Fuse 1: Liquidity = RED**; **Fuse 3: Revenue Cliff = RED**; **Fuse 2: Solvency = AMBER**.
- **The Shortest Fuse Rule:** Fuse 1 is handled first because payroll, vendor commitments, and immediate cash failure will hit before the client loss fully works through the P&L.
- **The One Thing:** Collect the single largest overdue receivable or draw unused CC/OD capacity this week to extend runway immediately.
- **90-Day Direction:** **This Week** extend cash runway by 2-4 weeks; **This Month** negotiate a phased reduction or replacement plan for the at-risk client; **This Quarter** reduce concentration so no single client can relight Fuse 3 this easily.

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
