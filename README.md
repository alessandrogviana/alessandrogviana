<img src="assets/banner.png" alt="Alessandro Gomes Viana, AI Engineer: multi-agent systems, RAG and automation" width="100%">

I build AI systems that run every day in a real business: agents that answer customers, search that cites its sources, and automations that know when to stop and call a person.

Founder of [Infinity Intelligence](https://infinityintelligence.com.br). Based in Curitiba, Brazil. Open to remote roles and contracts, including US hours.

**[LinkedIn](https://www.linkedin.com/in/alessandro-gomes-viana)** · **[Website](https://infinityintelligence.com.br)** · [Português](README.pt-BR.md)

## Systems I run

**Multi-agent customer conversations**<br>
Agents read the history and business rules, then draft a reply. Code checks it before it is sent.<br>
*Result: the backup model scores within about 1 point of the primary in evaluation.*

**Agent operations on Hermes**<br>
I extended [Hermes Agent](https://github.com/NousResearch/hermes-agent), an open-source project by Nous Research, with Python and Node.js services: scheduled routines, conversation history, audio and image understanding, and sending guardrails.<br>
*Result: services restart on their own after a failure, and automatic sending stops when no approved model is available.*

**Knowledge assistant (RAG)**<br>
Hybrid search on pgvector. Every answer cites its source, and code rejects citations that do not exist.<br>
*Result: over 90% correct in evaluation.*

**CRM and job queue**<br>
Next.js, TypeScript and PostgreSQL, with Python services collecting and enriching data.<br>
*Result: AI cost per qualified lead cut by more than half.*

**Website production pipeline**<br>
Reusable Claude Code skills with automated performance and quality checks before release.<br>
*Result: 190+ sites published.*

### Inside the conversation system

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/system-mobile-dark.png">
  <source media="(max-width: 600px)" srcset="assets/system-mobile-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-dark.png">
  <img src="assets/system-light.png" alt="A message arrives, context is loaded, the primary model drafts a reply with a backup model ready, code checks the draft, and the reply is either sent or handed to a person. Every step is recorded in the CRM." width="100%">
</picture>

The code is private because it runs a live business. I am happy to walk through the architecture and the decisions behind it on a call.

## Also building

**Dozen, AI planning app**<br>
Next.js and Supabase, with row-level access rules, background AI jobs, per-user token limits and a monthly AI spend cap.<br>
*Status: pre-launch, tested in a preview environment.*

**Kaidrel's Journey, 2D RPG**<br>
Phaser, TypeScript and PostgreSQL, with automated tests for quests, maps and battles.<br>
*Status: in development, runs locally.*

## Stack

- **AI:** Claude, Gemini and OpenAI APIs, agents, RAG, evaluation, Hermes Agent, Claude Code
- **Backend:** Python, FastAPI, Node.js, TypeScript, PostgreSQL, pgvector, Supabase
- **Frontend:** React, Next.js
- **Automation:** n8n, webhooks, job queues
- **Quality and delivery:** Vitest, Playwright, Docker, Linux, Vercel

## Background

Programming since 2009, in telecom, education and e-commerce, including IT management. I have worked with PHP, C#/.NET, Oracle and MySQL, so I am comfortable connecting new AI systems to the software a company already has.
