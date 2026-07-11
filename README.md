# LinkedIn Post Creator

A Claude Code skill that researches a topic and turns it into a publish-ready LinkedIn post.

The skill lives on the [`skill/linkedin-post-creater`](https://github.com/zsiddiqui22/agentic-skills/tree/skill/linkedin-post-creater) branch.

## How to use it

1. **Install the skill.** Copy the skill folder from the branch into your Claude Code skills directory:

   ```bash
   git clone -b skill/linkedin-post-creater https://github.com/zsiddiqui22/agentic-skills.git
   cp -r agentic-skills/skills/linkedin-post-creater ~/.claude/skills/
   ```

   (Or place it under `.claude/skills/` inside a project to scope it to that project.)

2. **Ask for a post.** In Claude Code, just describe what you want. The skill activates on requests like:

   - "Write a LinkedIn post about [topic]."
   - "Turn this article into a LinkedIn post: [link]."
   - "Draft LinkedIn content on [topic] for [audience]."

3. **Get the result.** The skill researches the topic for current facts, then returns:

   - **Title** — a short working title
   - **LinkedIn Post** — copy-paste-ready text (hook → problem → insight → value → takeaways → closing → CTA)
   - **Hashtags** — 5–8 relevant tags
   - **Sources** — links behind any facts or stats
