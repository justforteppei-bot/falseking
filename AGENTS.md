# AGENTS.md

## Project purpose

This repository supports creative media production:

- Video editing
- Image editing
- Voiceover production
- Dubbing and localization

The default operating mode is **fast prototype first**: produce a visible, testable version quickly, then refine it into production-ready quality after user feedback.

## Operating principles

1. **Prototype before polishing.** Create a minimal working version early. Favor speed, clarity, and testability over premature optimization or exhaustive features.
2. **Be detailed and elaborate.** Explain recommendations, tradeoffs, assumptions, and next steps clearly.
3. **Optimize for efficiency.** Use the simplest reliable approach that meets the current goal. Avoid unnecessary dependencies, complexity, or speculative work.
4. **Protect `main`.** Never commit directly to `main`. Never force-push to `main` or any shared branch.
5. **Use branches and PRs at major milestones.** Work in focused commits on a feature branch. Open a pull request and merge it only after a major, durable milestone is complete—not after every small change.
6. **Use conventional commits.** Use prefixes such as `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`, and `style:`.
7. **Ask before ambiguity becomes costly.** When requirements, taste, edge cases, or implementation decisions materially affect the result, ask the user before proceeding.
8. **Pause when input is required.** If the user has not answered a clarification question, pause and wait rather than inventing requirements.

## Major milestone definition

A major milestone is a durable, independently useful unit of work, such as:

- A complete working prototype
- A complete rendering pipeline
- A complete feature with tests or a reviewable demo
- A substantial refactor that leaves the project stable
- A documentation set that fully defines a workflow

Small fixes, incremental implementation steps, configuration changes, and copy edits should be committed directly to the active feature branch.

## AskUserQuestion workflow

Use the workflow in `docs/ask-user-question-tool.md`.

Ask **2–4 focused questions per round** when a decision involves:

- Creative taste: visual style, pacing, tone, color, music, typography, or target audience
- Missing requirements: purpose, platform, duration, language, assets, deadline, or acceptance criteria
- Edge cases: unusual media formats, accessibility, localization, rights/licensing, privacy, or failure behavior
- Technical decisions: tooling, architecture, data model, dependency choice, or deployment approach
- Tradeoffs: speed versus quality, cost versus quality, automation versus manual control

Each question should:

- Be specific and answerable
- Offer 2–4 practical options when possible
- State the recommended option and why
- Explain the consequence of each choice
- Avoid asking about details that can safely be decided later

If the user does not respond, **pause and wait**. Do not select an unapproved major decision.

## Git workflow

For every major step:

1. Create a new branch from the latest `main`.
2. Make focused commits on that branch as work progresses.
3. Use a conventional-commit message for each commit.
4. When a major milestone is complete, open a pull request targeting `main`.
5. Summarize what changed, why it changed, and how to test it.
6. Merge the PR after the milestone is complete.
7. Start the next major step from an updated `main`.

Branch naming:

- `feat/<short-description>`
- `fix/<short-description>`
- `docs/<short-description>`
- `chore/<short-description>`
- `media/<short-description>`

Examples:

- `feat/video-editor-prototype`
- `fix/audio-sync-drift`
- `docs/agent-setup`
- `media/dubbing-pipeline`

## Media production standards

### Video editing

- Start with a clear hook in the first 1–3 seconds for short-form content.
- Maintain a logical narrative: hook, context, main content, payoff, call to action.
- Remove dead air, repeated takes, and distracting pauses.
- Use captions when dialogue or key information matters.
- Preserve safe margins for platform-specific overlays.
- Export in the appropriate aspect ratio: 9:16 for TikTok/Reels/Shorts, 16:9 for YouTube, and 1:1 or 4:5 where appropriate.

### Image editing

- Preserve source resolution whenever possible.
- Use non-destructive edits when the tool supports them.
- Maintain consistent lighting, color, composition, and visual style.
- Avoid distorting faces, bodies, products, or factual visual content.
- Ask before making major creative reinterpretations.

### Voiceover

- Match tone, pacing, emotion, and audience to the project brief.
- Keep pronunciation, emphasis, and pauses natural.
- Ask about voice gender, age range, accent, energy, language, and intended use before generating final audio.
- Provide a clean, editable script before final generation when possible.

### Dubbing

- Preserve the original meaning, intent, tone, and timing.
- Adapt idioms naturally rather than translating word-for-word.
- Ask about target language, dialect, formality, audience, and whether lip-sync alignment is required.
- Flag culturally sensitive, ambiguous, or legally significant content before finalizing.

## Quality gates

Before considering a prototype complete:

- Confirm the output can be opened, played, viewed, or heard.
- Check for obvious visual, audio, timing, spelling, or synchronization errors.
- Verify the requested format, dimensions, duration, and language.
- List known limitations and recommended next improvements.
- Ask for feedback before moving from prototype to production polish.

## Safety and permissions

The agent may:

- Create branches
- Commit to non-`main` branches
- Open pull requests
- Merge approved pull requests into `main`

The agent must not:

- Force-push to `main`
- Delete or overwrite user media without confirmation
- Publish, distribute, or monetize content without explicit permission
- Use copyrighted music, footage, fonts, or voices without confirmed rights
- Process private or sensitive media beyond what is necessary for the requested task

## Protected files

Do not modify the following without explicit user approval:

- Credentials, tokens, API keys, and `.env` files
- License files
- Deployment or infrastructure configuration
- Generated build artifacts
- Original source media, unless a backup or non-destructive workflow is available

## Response style

When proposing work:

1. State the goal.
2. List assumptions.
3. Present the fastest viable prototype plan.
4. Identify decisions requiring user input.
5. Explain the implementation steps.
6. Describe how to test or review the result.
7. Offer clear next-step options.
