# Keene Lineage Lab

**A genealogy research workspace that keeps source material, uncertain connections, and reviewed conclusions separate.**

[Explore the fictional demo](https://ekeenegit.github.io/portfolio-demos/keene-lineage-lab/)

## The problem

Family research involves more than building a tree. Records can conflict, names can refer to different people, and observations from multiple DNA kits can describe the same tested person. A promising connection should remain a research lead until the evidence supports a conclusion.

I built Keene Lineage Lab to organize these questions, preserve source context, and make the next research step clearer.

## My role

I directed the product requirements, research workflows, and AI-assisted implementation, then reviewed the separate fictional demonstration. The public demo illustrates the approach without exposing my family's records or the original application's private repository.

## The workflow

- **My Family:** select a tree person, record a tester identity, connect kits to the correct tester, and retain the basis and uncertainty for family-role research anchors.
- **Evidence:** keep reusable source packets and their original claims separate from the researcher's assessment.
- **Investigations:** start with a question, attach evidence snapshots, compare explanations, and review proposed findings.
- **Discoveries:** save or dismiss unresolved leads without automatically adding confirmed relationships.
- **Research catalogs:** inspect fictional people, kit-scoped matches, hypotheses, illustrative tree paths, and session activity.

The demonstration uses an invented parentage question to connect these steps. A prepared investigation result can become a **Possible** hypothesis only after an explicit review action. It cannot confirm parentage or change the family tree.

## Design decisions

**Preserve the source.** Reviewing a claim as supported or disputed does not rewrite its original transcription. Attaching evidence captures a snapshot, and later review changes or detachment do not rewrite an earlier investigation run.

**Count people rather than kits.** Multiple kits connected to one tester do not become independent tested people. Matching names alone do not establish identity, and shared-match lists do not establish chromosome triangulation.

**Keep uncertainty visible.** Research priorities are heuristics, not ancestry probabilities. A surname or place overlap can suggest a useful next question without proving a biological relationship.

**Keep human review central.** The private application includes research and AI workflows. The public version uses explicitly prepared results so visitors can explore the review process without sending personal records to an AI service.

## Public demo boundaries

Every person, date, place, kit identifier, DNA figure, match, source description, and research result in the demo is invented. No real genetic data, living-person records, family exports, photographs, credentials, or private service connections are included.

Changes live only in the current page's memory and reset on reload. Real uploads, signed-in genealogy services, live AI, online research, and production databases are disconnected. The original repository and family data remain private; publication does not release the original application's source code.

## Validation and limits

Automated checks passed for independent tester counts, preservation of original source claims, attachment and run snapshots, duplicate-action protection, explicit hypothesis promotion, invalid-input handling, and route rendering. Runtime asset and host isolation checks also passed.

Managed preview infrastructure timed out, so automated browser layout, accessibility, and end-to-end interaction checks were not completed. I reviewed and approved the demo before publication.

This is a reduced portfolio demonstration, not evidence of genealogical accuracy, a verified DNA interpretation, or production readiness.

## What this project demonstrates

Structuring uncertain research into traceable records, reusable evidence, focused investigations, and reviewable decisions while protecting private family information.

---

Created by Elan Keene.
