# Global AI Innovation Observatory

**An evidence-led application for seeing where AI activity is gathering—and what it might lead to next.**

[Explore the live Observatory](https://global-ai-observatory-elan.ekeene2412.chatgpt.site/)

## Why I built it

AI news is abundant, but individual announcements rarely explain the larger pattern. I wanted to connect research, companies, grants, infrastructure, and technical progress across the world: who is working on a capability, where resources are accumulating, and which breakthroughs might be approaching.

The goal is to help people investigate those patterns while making the evidence and uncertainty visible.

## My role

I defined the product direction, user journeys, evidence requirements, and breakthrough-focused outlook. I directed AI-assisted architecture and implementation, reviewed the working application, and iterated on company coverage, infrastructure and robotics, investment context, plain-language hypotheses, and navigation.

The project combines product strategy, data sourcing, analytical design, interface development, and an ongoing verification process.

## The experience

- **Global exploration:** a map and equivalent table connect country-level observations to their source records.
- **Current activity:** dated research, grants, company programs, and selected public disclosures show what is entering the observed pipeline.
- **Companies and capabilities:** documented programs connect organizations to the technologies and outcomes they are pursuing.
- **Outlook:** plain-language breakthrough hypotheses state what would count as progress, their time windows, supporting evidence, and limitations.
- **Evidence inspection:** readers can inspect source links, dates, geographic roles, and provenance. English translation links help readers access non-English titles and source pages.
- **Analyst:** deterministic, evidence-bound summaries help readers explore the snapshot without presenting unsupported answers as fact.

## Product decisions

**Separate invention, deployment, and capacity.** Research output, a product announcement, and a new compute facility represent different kinds of activity. The application preserves those distinctions.

**Connect money to its actual meaning.** Grant awards, investment announcements, and infrastructure commitments retain their stage and amount basis. A large budget can support a research direction; it does not prove a specific performance improvement.

**Make predictions testable.** The outlook uses concrete hypotheses rather than broad topic labels. Issued deadlines remain fixed when new evidence arrives. These hypotheses are exploratory and are not presented as calibrated breakthrough probabilities.

**Keep evidence traceable over time.** Source-event dates, first observation, and publication dates remain distinct. A historical event discovered today does not become evidence the system supposedly knew years ago.

**Preserve geographic limits.** Country-level evidence stays at country level. Headquarters, research affiliations, and deployment locations are not interchangeable. Missing evidence is not treated as zero activity.

## Implementation and operation

The application uses a static HTML, CSS, and JavaScript interface with a Python collection and API layer, a local SQLite evidence store, source-policy controls, and versioned publications. The map includes a fallback renderer and an accessible table alternative.

Daily scheduled work collects a bounded set of permitted public data, reviews selected company sources, checks the snapshot, and publishes changes. The current updater depends on its host being available; it is not a guaranteed always-on cloud service.

The original working application has been recovered into a private GitHub repository. The current public snapshot is included with the code; the larger historical archive remains separate. Moving the repository did not by itself move hosting or scheduled collection.

## Validation and limits

As of December 6, 2026, the public snapshot contains **43,525 evidence records and 952 company profiles**. These are observed coverage counts, not exhaustive worldwide totals or counts of unique breakthroughs.

The recovered application passed **94 automated tests**, company and navigation contracts, and GitHub checks. Offline restoration reproduced the current publication identifier and evidence count. Existing lint findings are documented separately; passing tests does not establish production readiness or forecasting accuracy.

Coverage varies by source, language, geography, and sector. Company announcements establish claimed activity, not independent confirmation. Forecast calibration, comprehensive commercial coverage, and full historical storage and hosting migration remain open work. No measured business impact or predictive accuracy is claimed.

## What this project demonstrates

Translating a strategic question about emerging technology into a working evidence product: connecting fragmented signals, making analytical assumptions explicit, and giving users a way to inspect both the pattern and the uncertainty behind it.

---

Created by Elan Keene.
