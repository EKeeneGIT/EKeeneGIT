# Wine CellarIQ

**A personal tool I built to track my wine inventory at home.**

[Explore the fictional demo](https://ekeenegit.github.io/portfolio-demos/wine-cellariq/)

## Why I built it

I wanted a practical way to know what wine I have at home, where it is stored, and what I might enjoy next. Wine CellarIQ brings my collection, storage locations, bottle history, and winery visits into one place.

This is a personal application built for my own use. The portfolio demo shows the workflow with invented records; it does not contain my real collection, purchases, photos, or visit history.

## My role

I defined the needs and workflows, directed AI-assisted implementation, and reviewed the demonstration. The work began with a real household inventory need rather than a commercial product plan.

## The workflow

- **Find a bottle:** search inventory and check its storage location, quantity, and recorded drinking guidance.
- **Add inventory:** review wine identity before adding a separate acquisition batch, preserving its purchase details and location.
- **Track changes:** record consumption, gifting, moves, or corrections without erasing the history. Recent undo creates a compensating event.
- **Review a label:** the private application supports AI-assisted label extraction. The public demo uses a clearly labeled prepared simulation, with editable fields and explicit confirmation before inventory changes.
- **Decide what to drink:** deterministic rules explain recommendations using owned quantities and recorded windows.
- **Remember wineries:** personal ranks remain authoritative, with dated visits and supplemental scores shown separately.

## Decisions that matter

Wine identity is separate from bottle quantity and purchase history. Owning the same wine in two places should not require two unrelated wine identities.

Missing information stays visible. Bottles without pricing evidence are counted and excluded from estimated values; currencies remain separate. Unknown drinking windows remain unknown, and guidance never labels a bottle expired.

Automation assists review. The demo illustrates an inferred drinking-window suggestion with its confidence, explanation, and an explicit apply or dismiss decision. It is fictional evidence, not live wine research. Values are illustrative ranges, not appraisals or guaranteed resale prices.

## Public demo boundaries

The public version is an independent, reduced demonstration with fictional wines, wineries, prices, locations, and visits. Changes stay in the current page's memory and reset on reload. Real camera capture, uploads, AI services, accounts, database connections, imports, and backup/restore are not connected.

The original application and source repository remain private. Publishing this demonstration does not release the original application's source code.

## Validation

Automated checks passed for inventory and currency totals, invalid-change handling, compensating undo, separate wine identities and batches, explicit evidence decisions, winery scoring, visit-history preservation, and route rendering. Runtime asset and content-security checks also passed.

Managed preview infrastructure timed out, so automated browser layout and accessibility checks were not completed. I reviewed and approved the demo before publication. These checks do not establish wine-identification accuracy, valuation accuracy, or production readiness of the reduced demo.

## What this project demonstrates

Turning a personal need into a working tool: connected records, understandable calculations, human-reviewed automation, and a usable inventory workflow.

---

Created by Elan Keene.
