# FinWise — Product Requirements Document (PRD)

**Author:** Igboke Paddy
**Last updated:** 2026-08-22
**Status:** Draft

---

## 1. Overview

FinWise is a personal finance app that makes budgeting simple for young adults through automatic insights, easy budgets, and savings goals. This PRD defines the MVP scope.

## 2. Problem & Opportunity

Young adults want financial control but find existing tools complex. A simple, motivating app that turns raw transactions into clear insights can build lasting money habits and earn long-term loyalty.

## 3. Objectives

- Turn spending data into clear, actionable insight.
- Make setting a budget take under 2 minutes.
- Motivate consistent saving.

## 4. User Stories

| ID | As a... | I want to... | So that... | Priority |
|----|---------|--------------|-----------|----------|
| US-1 | user | set a monthly budget by category | I control my spending | Must |
| US-2 | user | see where my money goes | I understand my habits | Must |
| US-3 | user | set a savings goal | I stay motivated to save | Must |
| US-4 | user | get bill reminders | I avoid late fees | Should |
| US-5 | user | see a weekly summary | I stay on top of finances | Should |
| US-6 | user | export my data | I own my information | Could |

## 5. Functional Requirements

1. **Budgets** — category limits with real-time tracking.
2. **Spending Insights** — auto-categorization and trend charts.
3. **Savings Goals** — targets with progress visualization.
4. **Bill Reminders** — recurring due-date notifications.
5. **Weekly Summary** — income vs. expenses recap.

## 6. Non-Functional Requirements

- Bank-grade security (encryption, secure auth).
- Fast, responsive mobile experience.
- Accurate transaction categorization.
- Accessible UI (WCAG AA).

## 7. Out of Scope (MVP)

- Investment tracking
- Credit score monitoring
- Shared/household budgets

## 8. Assumptions & Risks

- **Assumption:** Auto-insights motivate better habits than manual entry.
- **Risk:** Bank integration complexity → start with manual + import, add aggregation later.
- **Risk:** Trust concerns → emphasize security and privacy clearly.

## 9. Open Questions

- Which bank-aggregation provider fits our market and budget?
- Do we support manual entry alongside automatic sync at launch?
