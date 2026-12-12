# Opinion OS

**A private writing workspace that turns what I know into published points of view, with me approving every step.**

[Explore the fictional demo](https://ekeenegit.github.io/portfolio-demos/opinion-os/)

## Why I built it

Most AI writing tools start from a blank prompt and produce text that sounds like everyone else. I wanted the opposite: a workspace that starts from my own experience, research and beliefs, helps me build an argument I actually hold, and drafts in my voice. It should also make it easy to catch the patterns that make writing read as machine-generated.

This is a personal application built for my own thought-leadership writing. It runs locally on my machine; my profile, interviews, beliefs and drafts stay in a local database.

## My role

I defined the workflow, the editorial rules and the review gates, directed AI-assisted implementation, and reviewed each stage in use with my own topics and writing.

## The workflow

- **Research:** gather source material for a topic, with citations and excerpts kept alongside each claim.
- **Interview:** answer questions about the topic; the app extracts beliefs, marking which are core to my position.
- **Argument:** build a brief (thesis, reader, evidence, outline) from my material. Drafting stays locked until I approve the direction.
- **Draft:** a writer agent drafts in my voice from my founder profile, approved argument and evidence. Revisions keep their lineage, so the workspace shows pieces and their versions rather than a pile of drafts.
- **Review:** a reviewer panel and editor score originality, accuracy, voice and point of view. A mechanical style check flags common AI tells, such as "it's not X, it's Y" constructions and strings of one-line paragraphs, and the writer cleans them up before saving.
- **Reader objections:** chosen reader personas, such as a skeptic or a peer, argue with the draft and propose in-place edits that would answer them. Edits never invent evidence; they leave a placeholder for me to fill.
- **Approve and publish:** I approve each piece myself. Editing an approved piece clears the approval. Approved pieces move to a publishing queue.

## Decisions that matter

The human stays the author. Every gate that matters (argument, edits, approval, publishing) is an explicit decision of mine. Suggestions change a draft only when I accept them.

The system learns from my corrections. Notes I give the writer are turned into suggested updates to my founder profile, which I accept or dismiss; nothing is added without my review.

Nothing is lost. Every edit preserves the previous text in version history, restoring a version keeps the one it replaced, and unsaved edits are kept on the device until I save or discard them.

## Boundaries

The public demo is an independent, reduced demonstration with an invented founder, company, data and drafts. Writing, reviews, scores and reader objections are prepared examples; no live AI, accounts or external services are connected, and publishing is disabled. The style check runs the same deterministic rules as the private application. Changes stay in page memory and reset on reload.

The original application, its source code and its data, which is my own writing and research, remain private.

Scores and style checks are aids to my judgment, not measures of quality or guarantees that text will not read as AI-assisted. Drafts are AI-assisted; I review, edit and approve everything published under my name.

## Validation

Automated tests cover the review gates (editors and reviewers that fail never grant approval), version history and stale-write protection, the publishing queue, belief de-duplication, the style check, profile learning from notes, reader objections and revision lineage. Typecheck and lint pass, and I checked the drafting workspace at desktop and phone widths.

These checks do not establish writing quality, audience response or production readiness for other users.

## What this project demonstrates

Designing AI assistance around human judgment: a structured path from expertise to argument to published piece, with explicit review gates, preserved history and writing that stays recognizably mine.

---

Created by Elan Keene.
