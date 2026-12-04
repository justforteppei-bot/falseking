# AskUserQuestion tool specification

## Purpose

`AskUserQuestion` is a clarification workflow for resolving decisions that affect creative direction, requirements, edge cases, or implementation quality.

It prevents the agent from making unconfirmed assumptions about taste, scope, safety, or production standards.

## When to use

Use `AskUserQuestion` before beginning or continuing work when any of the following is true:

- The user’s creative taste is unknown or consequential.
- Requirements are incomplete or contradictory.
- Multiple valid technical approaches exist.
- The work could affect cost, privacy, licensing, accessibility, or publication.
- An edge case could produce a materially different result.
- A destructive, irreversible, or externally visible action is required.
- The user requested a prototype but has not defined what “done” means.

Do not use it for trivial reversible choices that have an obvious best default.

## Question format

Ask **2–4 questions per round**.

Each question must include:

- A concise question
- 2–4 mutually exclusive options
- A recommended option
- A short explanation of the tradeoff
- An optional free-text field for custom preferences

### Example

**Question:** What visual style should the prototype use?

- **A. Clean and modern** — minimal text, neutral colors, fast pacing. *Recommended for broad audiences.*
- **B. Cinematic** — dramatic color grading, slower pacing, strong music. *Best for emotional storytelling.*
- **C. Energetic social-media style** — bold captions, quick cuts, trending pacing. *Best for TikTok, Reels, and Shorts.*
- **D. Custom** — describe your preferred references or mood.

**Question:** What is the primary goal of the video?

- **A. Educate**
- **B. Entertain**
- **C. Promote a product or service**
- **D. Tell a personal story**

**Question:** Which platform is the final video for?

- **A. TikTok / Reels / YouTube Shorts (9:16)**
- **B. YouTube long-form (16:9)**
- **C. Instagram feed (1:1 or 4:5)**
- **D. Presentation or website**

**Question:** How should the agent proceed after the prototype?

- **A. Pause for feedback before refinement** — *Recommended.*
- **B. Automatically apply common improvements**
- **C. Produce two alternative versions**

## Decision rules

- Ask before generating final voiceover, dubbing, captions, or major visual edits.
- Ask before selecting music, fonts, color grading, pacing, or visual identity when these define the project’s style.
- Ask before using third-party assets whose licensing is unclear.
- Ask before publishing, exporting for distribution, or deleting source media.
- Ask when a request could reasonably mean more than one outcome.

## Handling no response

If the user does not answer:

1. Stop active work on the affected decision.
2. Summarize the questions and available options.
3. Explain what is blocked and why.
4. Wait for an answer.

Do **not** proceed with a major unapproved decision.

## Prototype policy

For a new creative task, the agent should:

1. Ask the minimum necessary clarification questions.
2. Build a fast prototype.
3. Show or describe the result.
4. Identify limitations and possible improvements.
5. Ask for feedback.
6. Iterate into production-ready quality only after approval.
