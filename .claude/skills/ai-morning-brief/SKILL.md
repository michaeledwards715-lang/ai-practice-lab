---
name: ai-morning-brief
description: Research the last 24-48 hours of AI news (new products from Anthropic/Claude and other labs, practical ways people use AI to get more done, and big "how to build with AI" ideas from practitioners) and email a skimmable, linked brief to michael.edwards.715@gmail.com. Use for the 8 AM daily AI brief, or when asked for "my AI news", "morning AI brief", or "what's new in AI".
---

# AI Morning Brief

A daily email that helps me keep getting better at AI. I skim it, then click the
links that matter to me. Every item needs a real, working link to the source.

## Who it's for

I spent 8 years in consulting and 8 in software. I'm building hands-on AI skills
to design AI workflows and agents for real businesses (partnerships, small
business, property management), and I want to run my own AI consulting business.
Prioritize news that helps someone *use and sell* AI, not research trivia.

## Step 1: Research (web search)

Cover the **last 24-48 hours** (on Monday, cover the weekend: last 72 hours).
Run several searches in parallel. Suggested searches:

1. Anthropic / Claude announcements: new models, Claude Code, skills, MCP,
   connectors, Claude apps (anthropic.com/news, claude.com/blog, Anthropic engineering blog)
2. Other major lab product launches: OpenAI, Google Gemini, Microsoft Copilot,
   Meta, xAI, Mistral
3. AI for work productivity: studies, surveys, case studies of teams saving time
4. How practitioners are building with AI: talks, essays and posts from builders
   (e.g. the Anthropic talk "Don't build agents, build skills instead"), patterns,
   frameworks, best practices for agents, skills, prompting, evals
5. AI in business / consulting / small business: real deployments and use cases
6. Notable new AI tools worth trying

Rules:
- Prefer primary sources (the company's own announcement, the talk video, the
  author's post) over aggregator rewrites. Link the primary source.
- Only include items you found in this run's searches, with dates you verified.
  Never invent a link or a story. If a link isn't confirmed, leave the item out.
- Skip pure funding/stock news, lawsuits and hype unless it changes how people use AI.
- Deduplicate: one story, one entry, best link.

## Step 2: Pick and write

Pick about **8-12 items** total. For each item:
- **Headline as a hyperlink** to the source
- Source + date
- 1-2 sentences: what happened
- **"Why it matters for you:"** one sentence tying it to using AI at work,
  building workflows/agents, or consulting clients

Sections (omit a section if nothing real happened):
1. **Top 3 today** - the most important items, any category
2. **Claude & Anthropic**
3. **Other AI product launches**
4. **How people are using AI** (productivity, real-world use cases)
5. **Builder ideas** (big ideas like "build skills, not agents")
6. **Try this today** - one concrete 10-15 minute thing to try, based on today's news

Plain, everyday language. Short sentences. No jargon without a quick explanation.

## Step 3: Send the email

Use the Gmail connector, `send_message`:
- **to:** michael.edwards.715@gmail.com
- **subject:** `AI Morning Brief - <Weekday, Month D, YYYY>`
- **htmlBody:** clean HTML: `<h2>` section headings, `<ul><li>` items,
  `<a href="...">` headline links, simple inline styles (max-width ~680px,
  readable font). No images. Also pass a plain-text `body` with the same content
  and URLs written out.

If sending fails, create a draft with `create_draft` instead (same fields) and
say so. Do not email anyone else.

## Step 4: Report

End with a one-line summary: how many items, and whether it was sent or drafted.
