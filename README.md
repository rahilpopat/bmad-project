<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00e5c3,50:8b6fd4,100:00e5c3&height=3&section=header" width="100%"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0d1117&height=160&text=bmad-project&fontColor=00e5c3&fontSize=36&fontAlignY=45&desc=BMAD%20METHOD%20%C2%B7%20AGILE%20AI%20DEVELOPMENT%20%C2%B7%20CLAUDE%20CODE&descAlignY=68&descSize=13&fontFamily=courier" width="100%"/>

<br/>

[![BMAD](https://img.shields.io/badge/BMAD-METHOD-00e5c3?style=flat-square&labelColor=0d1117)](https://github.com/bmad-code-org/BMAD-METHOD)
[![Claude Code](https://img.shields.io/badge/CLAUDE-CODE-8b6fd4?style=flat-square&labelColor=0d1117)](https://claude.ai/code)
[![Python](https://img.shields.io/badge/PYTHON-100%25-00e5c3?style=flat-square&labelColor=0d1117)](https://python.org)
[![Status](https://img.shields.io/badge/STATUS-EXPLORATION-f5a623?style=flat-square&labelColor=0d1117)](https://github.com/rahilpopat/bmad-project)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00e5c3,50:8b6fd4,100:00e5c3&height=3&section=header" width="100%"/>

</div>

<br/>

## > what_this_is

```
An exploration of the BMAD Method — Breakthrough Method for Agile
AI-Driven Development — installed and tested inside Claude Code.

Not a finished product. A deliberate experiment.
```

Before building my own AI agent systems from scratch, I wanted to understand what structured AI development frameworks already exist and how they work under the hood. BMAD was the most mature option in the Claude Code ecosystem.

<br/>

---

## > what_is_bmad

The BMAD Method is an AI-driven agile development framework with specialised agents for each role in a software team — Product Manager, Architect, Developer, Scrum Master, UX Designer, and more. Each agent has a defined persona, a specific job, and hands off to the next agent via structured documents.

```
Analyst → PM → Architect → Scrum Master → Developer → QA
  ↓         ↓       ↓            ↓              ↓        ↓
Brief     PRD   Architecture  Stories      Implementation  Tests
```

The core idea: instead of prompting an AI ad-hoc, you run structured workflows where each agent reads the previous agent's output. Documentation drives the process, not the chat window.

→ Original framework: [github.com/bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)

<br/>

---

## > what_i_learned

- How BMAD structures agent handoffs through markdown files — same pattern I now use in my own agent systems
- The `.claude/skills` architecture — how to give Claude Code specialised context per role
- Where BMAD shines: complex, multi-phase projects that need structured planning
- Where BMAD adds friction: small, fast-moving projects where the overhead outweighs the benefit
- The documentation-first principle is genuinely valuable — it forces clarity before code

<br/>

---

## > where_this_is_going

```
Still evaluating. Most likely use case:
a larger product build where structured planning
across multiple agents makes sense.

For now — the principles inform how I design
my own agent systems.
```

The file-based coordination pattern (agents read and write markdown, no direct API calls between them) directly influenced how I structured my [one-person-ai-company](https://github.com/rahilpopat) agent architecture.

<br/>

---

## > related_work

Projects where these ideas are being applied:

- 🔭 [personal-ai-research-assistant](https://github.com/rahilpopat/personal-ai-research-assistant) — daily AI digest agent, commit-aware synthesis
- 🤖 one-person-ai-company *(in progress)* — multi-agent system built on file-based coordination

<br/>

---

<div align="center">

Exploration in progress. Not everything needs to ship.

[github.com/rahilpopat](https://github.com/rahilpopat)

<br/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:8b6fd4,50:00e5c3,100:8b6fd4&height=3&section=footer" width="100%"/>

</div>
