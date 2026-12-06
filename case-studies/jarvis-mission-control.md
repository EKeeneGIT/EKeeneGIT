# Jarvis Mission Control

**A personal workspace for understanding my projects, coordinating AI advisors, and following through on next actions.**

[Explore the fictional demo](https://jarvis-mission-control-demo.ekeene2412.chatgpt.site)

## Why I built it

When several projects are moving at once, I want to know what stage each has reached, whose lap it is in, what is blocked, and what should happen next.

Jarvis brings that portfolio view together with an assistant and specialized advisor workflows. Mission Control holds the project facts; the assistant helps interpret them and propose next steps.

## My role

I defined the product direction, advisor roles, workflows, and interface requirements, and directed AI-assisted implementation. I reviewed the demonstration and supplied screenshots of the actual application to guide its sphere entrance, persistent Jarvis panel, Momentum, Agent HQ, and War Room.

The public version uses invented projects, tasks, conversations, rewards, and companion-app suggestions. It contains none of my real project records or personal conversation history.

## The experience

- **Sphere entrance:** clickable portfolio nodes introduce projects and open their details.
- **Portfolio views:** overview, project table, Kanban, attention flags, and a priority matrix expose stage, ownership, blockers, and next actions.
- **To-Do:** linked tasks can be completed or reopened without silently changing project stage.
- **Agent HQ:** visual departments explain advisor responsibilities and connect to a focused review.
- **War Room:** a prepared Researcher, Builder, and Operator discussion ends with one proposed next action. Context, Actions, and History distinguish facts, proposals, and decisions.
- **Idea Inbox:** ideas remain separate from active projects until explicitly promoted.
- **Momentum and rewards:** the companion, challenges, and progress cards illustrate follow-through using fictional credits.
- **Jarvis panel:** prepared briefings respond to the fictional portfolio. A microphone and voice-command preview signal the original application's voice interface; the demo does not listen, record, or speak.

## Product decisions

**Keep facts separate from recommendations.** Starting a review does not change project data. Approval applies the proposed next action once; rejection preserves current state. If the project changed after the review, a stale approval is blocked.

**Bound the discussion.** The public War Room uses a fixed three-turn example and one synthesis. It illustrates advisor coordination without implying that live agents are running.

**Connect reflection to action.** Advisor roles and room briefs explain a decision, while the dashboard preserves the owner, blocker, and next step.

**Make progress feedback explicit.** A demo challenge awards five fictional credits once per project. Reward redemption deducts its demo-credit cost once, and reset restores the examples. These values do not establish productivity improvements or behavioral outcomes.

## Public demo boundaries

This is a separate, reduced interactive demonstration that retains the original application's visual direction and mascot artwork. The screenshots supplied as layout references are not published in the demo.

No real project data, personal tasks, conversations, files, location, weather, health records, financial balances, or live cellar data are included. Live AI, email, microphone capture, speech services, uploads, external integrations, and background jobs are disconnected. Responses and room activity are visibly labeled as prepared simulations.

Edits live in page memory and reset on reload. The original application and repository remain private. Publication does not release their source code or history.

## Validation and limits

Automated checks passed for project edits, invalid-input handling, task isolation, approval and rejection, stale-proposal protection, one-time idea promotion, route rendering, advisor profiles, review views, prepared summaries, fictional reward credits, redemption, and reset. Build and runtime asset checks also passed.

Managed preview infrastructure remained unavailable, so automated browser layout and accessibility checks were not completed. I reviewed and approved the demo before publication.

The demonstration does not establish autonomous-agent performance, measured productivity gains, or production readiness.

## What this project demonstrates

Turning a personal project-management need into portfolio visibility, role-based analysis, explicit human decisions, and feedback that encourages follow-through.

---

Created by Elan Keene.
