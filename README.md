# linkedin-post-creater

A reusable skill that researches a topic and turns it into a publish-ready LinkedIn post. It's written in plain Markdown ([`SKILL.md`](https://github.com/zsiddiqui22/agentic-skills/blob/skill/linkedin-post-creater/skills/linkedin-post-creater/SKILL.md)), so it works with **any LLM or agent** — not just Claude Code.

## How to use it with any LLM / agent

Pick whichever fits your setup:

### Claude Code / Claude Agent SDK

Drop the skill folder into your skills directory and it loads automatically:

```bash
git clone -b skill/linkedin-post-creater https://github.com/zsiddiqui22/agentic-skills.git
cp -r agentic-skills/skills/linkedin-post-creater ~/.claude/skills/
```

Then just ask: *"Write a LinkedIn post about [topic]."*

### ChatGPT, Gemini, Grok, or any chat LLM

Copy the contents of `SKILL.md` and paste it as your **system prompt** (or the first message), then send your topic:

```
<paste SKILL.md here>

Topic: <your topic, article, or raw notes>
```

### Custom agents (LangChain, CrewAI, AutoGen, OpenAI/Anthropic APIs, etc.)

Load `SKILL.md` as the agent's instructions / system prompt, and give it web-search or fetch tools so it can research before writing:

```python
with open("skills/linkedin-post-creater/SKILL.md") as f:
    system_prompt = f.read()
# pass system_prompt as the agent's system/instructions, then send the topic as input
```

## What you get back

- **Title** — a short working title
- **LinkedIn Post** — copy-paste-ready text (hook → problem → insight → value → takeaways → closing → CTA)
- **Hashtags** — 5–8 relevant tags
- **Sources** — links behind any facts or stats

> The full skill definition lives on the [`skill/linkedin-post-creater`](https://github.com/zsiddiqui22/agentic-skills/tree/skill/linkedin-post-creater) branch.

## Author

Zohaib Siddiqui — [www.zsiddiqui.me](https://www.zsiddiqui.me)
