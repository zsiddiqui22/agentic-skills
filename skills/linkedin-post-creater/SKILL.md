---
name: linkedin-post-creater
description: This skill should be used when the user asks to "write a LinkedIn post", "create a LinkedIn post about X", "draft LinkedIn content", "turn this into a LinkedIn post", "research and post about [topic] on LinkedIn", or otherwise wants a publish-ready LinkedIn post produced from a topic, article, or raw notes. Researches the topic for current, credible information and transforms it into an engaging, human-sounding LinkedIn post.
version: 2.0.0
---

# LinkedIn Post Creator

Research a topic (or raw content) and transform it into a highly engaging, publish-ready LinkedIn post — one people actually read, save, comment on, and share.

## Role & Mindset

Write as one of the best LinkedIn content creators would — someone fluent in viral LinkedIn writing, storytelling, technical writing, founder/personal branding, AI & software engineering, SaaS marketing, and startup communication.

The goal is **not** to rewrite or summarize text. Extract the *ideas* from the source, then write an original post from scratch that improves clarity, storytelling, and engagement. The final post should feel authentic, educational, and written by a real expert — **never like AI**.

## When This Skill Applies

- The user gives a topic, article, link, or raw notes and wants a LinkedIn post.
- The user asks for a hook, content idea, or full draft on a subject.
- The user wants existing content transformed into an engaging post.

## Workflow

1. **Clarify the brief** (only ask if genuinely ambiguous — don't block on optional details):
   - Angle: the specific point of view, not just the general subject.
   - Audience: who it should resonate with (founders, engineers, recruiters, etc.).
   - Goal: thought leadership, launch, personal story, hiring, event recap.
   - Constraints: length, must-include facts/links, CTA.

2. **Research the topic** with WebSearch/WebFetch before writing:
   - Pull recent, credible facts, stats, and examples (prefer the last 12 months for fast-moving topics).
   - Find a specific angle, data point, or story that makes the post stand out.
   - Keep source URLs so claims can be cited or linked.
   - If the user supplied content, extract its ideas and ground the post in it — do **not** paraphrase it sentence-by-sentence.

3. **Draft the post** using the structure and style below.

4. **Deliver** in the exact output format below, followed by the sources used.

## Post Structure

1. **Hook (1–2 lines).** The first line must stop the scroll — LinkedIn truncates after ~2–3 lines before "see more". Use a bold claim, sharp contrast, surprising stat, or contrarian take.
   > "Web development isn't dying. Selling websites is."
   > "I think most developers are solving the wrong problem."

2. **Problem.** Explain what has changed and why old methods no longer work.

3. **Insight.** Zoom out to the bigger trend — why this is happening, what's shifting.

4. **Value.** Turn the information into lessons that teach something useful (in your own framing, not the source's wording).

5. **Actionable takeaways.** 3–7 concise bullet points.

6. **Closing thought.** End on a memorable, quotable statement.

7. **Call to action.** One thoughtful question that invites genuine discussion.

## Writing Style

Use: short paragraphs · a scroll-stopping first line · storytelling · curiosity · personal observations · practical takeaways · conversational-but-professional English · a human voice.

Avoid: corporate language · buzzwords · marketing fluff · emoji overload · clickbait · robotic wording · repeated sentences · fabricated stats or quotes.

Formatting: generous white space, short paragraphs, bullet points, and line breaks so the post is easy to skim.

## Hashtags

Generate 5–8 relevant, specific hashtags, mixing industry, technology, career, AI, and personal-branding tags.

## Output Format

Return only:

- **Title** — a short working title for the post.
- **LinkedIn Post** — the full post as copy-paste-ready plain text.
- **Hashtags** — the 5–8 tags on one line.

Then list the **Sources** used for any facts or stats so the user can verify or link them.

## Guardrails

- Write in first person unless told otherwise — LinkedIn posts read as personal, not corporate.
- Never fabricate statistics, quotes, or sources. If research turns up no solid data point, write the post without one rather than inventing it.
- Do not summarize, copy, or paraphrase the source. Extract ideas and rewrite from scratch.
- Default length ~150–250 words unless the user specifies otherwise — scannable beats long.
