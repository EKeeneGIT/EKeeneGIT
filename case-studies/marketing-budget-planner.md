# Marketing Budget Planner

**Connecting growth assumptions, marketing allocations, and reviewed spending in one planning workflow.**

[Try the public fictional demo](https://ekeenegit.github.io/portfolio-demos/marketing-budget-planner/)

## The business problem

A marketing budget needs to connect company growth assumptions with people costs, program spending, monthly timing, and actual expenses. When those decisions live in separate spreadsheets, it becomes harder to see what changed, compare alternatives, or reconcile spend.

I built Marketing Budget Planner to bring these decisions into a shared workflow. A key product idea is to give planners historical spending context alongside their own assumptions, so they can assess a budget with a clearer frame of reference.

## My role

I defined the business problem, product requirements, planning logic, and user workflows, and directed AI-assisted implementation and validation. I reviewed the demo and guided revisions to preserve the original application's Budget Tracker, Expenses, and Summary structure.

## How the demo works

- **Topline Plan:** connects starting ARR, growth, churn, and the marketing allocation percentage with a multi-year plan, annual headcount costs, and programmatic spending.
- **Budget Tracker:** groups editable line items by category, with forecast amounts, status, timing, notes, and linked fictional expenses.
- **Monthly Spread:** distributes planned spending across months while preserving annual totals.
- **Expenses:** drafts a mapping for human review. Only explicit approval adds an expense to monthly actuals. Rejected proposals leave approved spending unchanged.
- **Summary:** combines planning cards, monthly and quarterly charts, category variances, and comparisons with scenarios the user creates.

The research notes and illustrative assumptions explain the limits of available peer data. Broader SaaS findings are labeled as context; a current representative GovTech-only spending dataset has not been verified. These figures are planning references, not spending recommendations.

## Product decisions

**Keep the planner in control.** Assumptions remain editable. Prepared examples can demonstrate expense mapping, but arbitrary text becomes a manual draft rather than a claim of AI extraction.

**Separate forecasts from recorded spending.** Approval adds to actuals; it does not replace a month's existing expenses. Actuals are shared across scenarios in this demo, while forecast allocations can differ.

**Make calculations inspectable.** Charts include exact-value tables. CSV export and printing support review outside the app. Variance is actual spending minus forecast, so a negative amount means recorded spend is below forecast.

**Publish a safe demonstration.** The public app is an independent, reduced demonstration with fictional budgets, vendors, and expenses. Edits live in the current page's memory and reset on reload. It has no database connection, real receipt uploads, AI extraction, or confidential company data. The original application and its source repository remain private.

## Validation and limits

Checks covered cent-level reconciliation, scenario independence, headcount and expense propagation, approval and rejection behavior, duplicate handling, CSV export, printing, responsive layouts, and automated accessibility scans.

The demo demonstrates product design and working calculations. It does not establish customer adoption, realized savings, predictive accuracy, or production readiness. Real receipt processing and integrations are outside the public demo, and Excel export is disabled.

## What this project demonstrates

Business-led product design that connects GTM planning, financial assumptions, human review, and operational reporting. The portfolio artifact shows the workflow and its assumptions without disclosing the private application.

---

Created by Elan Keene. This public demonstration does not release or license the private application's source code.
