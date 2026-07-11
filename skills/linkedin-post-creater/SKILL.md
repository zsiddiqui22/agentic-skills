---
name: linkedin-post-creater
description: This skill should be used when the user asks to "write a LinkedIn post", "create a LinkedIn post about X", "draft LinkedIn content", "research and post about [topic] on LinkedIn", or otherwise wants a LinkedIn-ready post produced from a topic. Researches the topic for current, credible information and turns it into a publish-ready LinkedIn post.
version: 1.0.0
---

# LinkedIn Post Creator

Researches a given topic and drafts a LinkedIn post ready to publish.

## When This Skill Applies

- The user gives a topic (or a link/article) and wants a LinkedIn post written about it.
- The user asks for LinkedIn content ideas, a hook, or a full draft on a subject.
- The user wants a post updated with current facts, stats, or examples.

## Workflow

1. **Clarify the brief** (only ask if genuinely ambiguous — don't block on optional details):
   - Topic/angle: what's the specific point of view, not just the general subject?
   - Audience: who should this resonate with (e.g., recruiters, founders, engineers)?
   - Goal: thought leadership, product/launch announcement, personal story, hiring, event recap?
   - Tone: professional, conversational, bold/contrarian, storytelling?
   - Constraints: length preference, must-include facts/links, hashtags, CTA.

2. **Research the topic** using WebSearch/WebFetch before writing:
   - Pull recent, credible facts, stats, or examples (prefer sources from the last 12 months for fast-moving topics).
   - Look for a specific angle, data point, or story that makes the post stand out rather than generic commentary.
   - Note source URLs so claims can be cited or linked if the user wants.
   - If the user supplied a source article/link, fetch and ground the post in it rather than re-researching from scratch.

3. **Draft the post** following LinkedIn conventions:
   - **Hook (first 1–2 lines)**: the strongest line, since LinkedIn truncates after ~2–3 lines before "see more". Lead with a bold claim, surprising stat, question, or contrarian take — not a throat-clearing intro.
   - **Body**: short paragraphs (1–3 sentences), generous line breaks, no dense walls of text. Concrete specifics (numbers, examples, named outcomes) beat vague generalities.
   - **Structure options** depending on goal: story arc (situation → tension → resolution → lesson), listicle (3–5 crisp points), or contrarian take (myth → reframe → evidence).
   - **Close**: a takeaway, question to invite comments, or clear CTA (not a hard sales pitch unless asked).
   - **Hashtags**: 3–5 relevant, specific hashtags at the end (skip if the user doesn't want them).
   - Avoid engagement-bait clichés ("Agree?", "Unpopular opinion:" used generically) unless it genuinely fits the angle.

4. **Deliver**:
   - Present the full post as plain text in a copy-paste-ready block.
   - Optionally offer one alternative hook/opening line if the topic supports a strong second angle.
   - List the sources used for any facts/stats so the user can verify or link them.

## Output Guidelines

- Default length: ~150–250 words (LinkedIn posts that are scannable outperform long essays, but follow the user's length preference if given).
- Write in first person unless told otherwise — LinkedIn posts read as personal, not corporate.
- Never fabricate statistics, quotes, or sources. If research doesn't turn up a solid data point, write the post without one rather than inventing it.
