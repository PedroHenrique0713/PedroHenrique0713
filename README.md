<a href="https://dev.pedroquadro.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PedroHenrique0713/PedroHenrique0713/main/profile/neofetch/dark.svg">
    <img alt="Pedro Henrique, AI Engineer in Brazil. A Fedora neofetch terminal with the ASCII Fedora logo, his stack, systems in production, open source work and live GitHub stats." src="https://raw.githubusercontent.com/PedroHenrique0713/PedroHenrique0713/main/profile/neofetch/light.svg">
  </picture>
</a>

[![Site](https://img.shields.io/badge/dev.pedroquadro.com-111827?style=flat-square&logo=vercel&logoColor=white)](https://dev.pedroquadro.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pedrohenriquequadro) [![Email](https://img.shields.io/badge/Email-39D353?style=flat-square&logo=gmail&logoColor=0D1117)](mailto:pluspedrohenrique@gmail.com)

## <img src="./profile/icons/user.svg" height="20" align="center" alt="" /> About

I build AI systems that run in production, not demos: LLM agents that handle 300+ leads a day, the server-side tracking that proves those leads converted, and the stack underneath, including Postgres schemas, webhooks, auth and the front end.

Today I'm a software engineer at **[Starhash](https://starhash.ai)**, a platform that licenses creators' likeness for generative AI, live with real billing, and an AI engineer at **Núcleo** and **Solabs**, building AI agents, integrations, conversion tracking and internal tools. Before that, I was the sole developer of a multi-tenant CRM. On my own time I run **[Revive360](https://github.com/revive360)**, an open source homebrew org for the Xbox 360.

Most of what I ship day to day is private code, so this profile has two halves: the systems I built but can't open, and the work you can audit yourself.

## <img src="./profile/icons/cpu.svg" height="20" align="center" alt="" /> Systems in production

**AI SDR agents · WhatsApp and Instagram**: qualification, meeting booking and direct CRM writes (Bitrix24, Pipedrive, RD Station), handling 300+ leads a day. Meta delivers the same webhook two or more times in parallel, milliseconds apart, so deduplication has to be cross-execution rather than in-memory; conversations that leave the agent's scope are handed to a human instead of guessed at. Guardrails run in production: off-topic conversations are discarded by topic, and a multimodal image check blocks obscene or shocking pictures (Gemini 2.5 Flash-Lite with a GPT-4.1 mini fallback).

**Server-side conversion tracking**: Meta CAPI and Google Ads offline conversions fed from CRM stage changes, which brought back attribution for campaigns reporting zero conversions. The root cause is rarely the pixel: it is usually the funnel the form posts to versus the one the automation reads.

**Multi-tenant SaaS CRM · 862 commits, 20 active clients**: sole developer, end to end: PostgreSQL schema with row-level security and Edge Functions, WhatsApp Inbox on the official Cloud API, Kanban pipeline, dashboards, and a React/TypeScript/Vite front end with route-level code splitting.

**Authentication, social login and ad integrations at Starhash**: 1,000+ commits since June 2026. Google and YouTube, TikTok and Instagram on OIDC/OAuth 2.0, each one approved in that platform's app review; Keycloak replaced with an in-house JWT layer (access token plus rotating refresh in an httpOnly cookie) in a Next.js + MongoDB product; Starboost, the integration with the ad accounts on Meta, TikTok and Google Ads; ownership checks on every authenticated route, locked behind CI guards; and a deploy gate on AWS EC2 that refuses to ship when a production secret is missing or reused.

**Operations panel and zero-knowledge vault at Núcleo**: flow and infrastructure monitoring, alerts, a daily digest, LLM-generated SEO reports with per-generation cost tracking and a client portal serving 13 agency clients (Next.js, TypeScript, PostgreSQL). Inside it, a credential vault the server cannot read: it stores only ciphertext, the private key lives in the browser's memory behind an Argon2id master password and a 24-word recovery phrase, and access shared through a team area is revoked the moment the area is removed.

**RAG agents with layered memory**: triage, FAQs and human handoff over an embedded knowledge base, cutting first-response time by 60%.

## <img src="./profile/icons/git-pull-request.svg" height="20" align="center" alt="" /> Open Source

Twenty patches merged upstream so far, in Supabase, QuestDB and Kestra:

- [supabase/supabase-js](https://github.com/supabase/supabase-js): [encode broadcast header fields as UTF-8](https://github.com/supabase/supabase-js/pull/2516) · [match response Content-Type case-insensitively](https://github.com/supabase/supabase-js/pull/2515)
- [supabase/supabase](https://github.com/supabase/supabase): [Apple Services ID must be first in Client IDs for web sign-in](https://github.com/supabase/supabase/pull/47707)
- [questdb/nodejs-questdb-client](https://github.com/questdb/nodejs-questdb-client): [accept BigInt values in intColumn()](https://github.com/questdb/nodejs-questdb-client/pull/63)
- [questdb/documentation](https://github.com/questdb/documentation): [TTL on materialized views](https://github.com/questdb/documentation/pull/482) · [query.timeout duration key](https://github.com/questdb/documentation/pull/483) · [Parquet and CSV export in the Result Grid](https://github.com/questdb/documentation/pull/484)
- [kestra-io/kestra](https://github.com/kestra-io/kestra): [memory-bounded execution log download](https://github.com/kestra-io/kestra/pull/20948), which streams the logs line by line instead of holding them in memory about three times over (closes [#826](https://github.com/kestra-io/kestra/issues/826))
- [kestra-io/plugin-digitalocean](https://github.com/kestra-io/plugin-digitalocean): [eleven merged PRs](https://github.com/kestra-io/plugin-digitalocean/pulls?q=is%3Apr+author%3APedroHenrique0713+is%3Amerged) adding snapshots, billing, volume resize, Spaces access keys, security scans and settings, CDN endpoints, App Platform deployments and reserved IPs
- [kestra-io/blueprints](https://github.com/kestra-io/blueprints): [Meta Conversions API CRM conversion leads blueprint](https://github.com/kestra-io/blueprints/pull/549)

The one I'd point at first is [supabase-js#2516](https://github.com/supabase/supabase-js/pull/2516): a UTF-8 byte-length mismatch was silently corrupting Realtime broadcast headers whenever a channel name carried an accent or an emoji. One side counted characters, the other counted bytes, so every test passed in plain English. Fixed with a regression test that failed before and passed after.

More in review at Supabase, QuestDB, Kestra, Cal.com and Future AGI: [live list](https://github.com/search?q=author%3APedroHenrique0713+is%3Apr+is%3Aopen+-user%3APedroHenrique0713+-user%3Arevive360+-user%3Astarhash-ai+-user%3ASOLABS-ORG&type=pullrequests).

## <img src="./profile/icons/package.svg" height="20" align="center" alt="" /> Maintainer: Revive360 and Tube360

**[Revive360](https://github.com/revive360)** is an open source homebrew org for the Xbox 360 that I founded and run. It has house rules (no piracy, no DRM circumvention, no Microsoft SDK), governance and contribution templates, a [devkit](https://github.com/revive360/devkit) with a pinned toolchain, an XBDM command line and an SDL3/Vulkan app template, and a [catalog](https://github.com/revive360/catalog) of apps with verifiable README badges.

**[Tube360](https://github.com/revive360/tube360)** is its first app: a native YouTube client for the Xbox 360 that needs no PC, with your own account (signed in with a TV code), live streams, YouTube Music, casting from the official YouTube app on your phone and sound on a Google Nest. It is C++ on the console's PowerPC CPU, with Vulkan (vulkan4xenon) and SDL3, and decodes H.264 and AAC on the console itself, up to 720p60 and 1080p30. Releases are built by CI with SHA256 sums and build attestation, and crash and startup reports from the field are scrubbed and grouped before they become issues. It reached 35 stars and 1,000+ release downloads within eight days of launch.

## <img src="./profile/icons/package.svg" height="20" align="center" alt="" /> Products I built and run

- **[Kostria](https://kostria.com.br)**: CLI plus SaaS that attributes LLM usage and spend to projects, models and people. Python, FastAPI, asyncpg and PostgreSQL, with rotating refresh tokens renewed under row locks (`FOR UPDATE`, and `FOR NO KEY UPDATE` to avoid deadlocks). Live.
- **[brain-template](https://github.com/PedroHenrique0713/brain-template)**: persistent, git-versioned memory for AI coding agents: semantic facts, session handoffs and skills in plain Markdown, shared across Claude Code, Gemini CLI and local models. No vendor database, no auto-compaction.
- **[claude-dongle](https://github.com/PedroHenrique0713/claude-dongle)**: usage-limit monitor for Claude Code: burn rate, overflow forecast and per-project consumption over the official OAuth usage API. Python, PyQt6.
- **[ultimate-claude-render](https://github.com/PedroHenrique0713/ultimate-claude-render)**: video from animated HTML. Claude writes the scene and the engine renders it frame by frame with narration, word-level captions, music and automated QA, on Linux, macOS and Windows (CI on all three).
- **[IdeiaTaker](https://app.ideiataker.space)**: bot-free capture of Google Meet captions as a clean, exportable Markdown transcript. No bot joins, no audio is recorded, and no model runs inside it by design: the AI layer is whichever one you bring. Chrome MV3, Next.js, Supabase.
- **BodyWay**: personal trainer app, Flutter + Supabase (RLS, 20 Edge Functions), live on [Google Play](https://play.google.com/store/apps/details?id=com.bodyway.app) and the [App Store](https://apps.apple.com/br/app/body-way/id6762882978).
- **[Cromo Certo](https://cromocerto.hypermind.space)**: sticker collectors' marketplace with trades, auctions and on-device album scanning. React 19, Supabase, Turborepo.

## <img src="./profile/icons/mail.svg" height="20" align="center" alt="" /> Contact

Based in Brazil (UTC-3), fully remote. English: professional working proficiency; all my open source work is in English.

Reach me on [LinkedIn](https://www.linkedin.com/in/pedrohenriquequadro) or by [email](mailto:pluspedrohenrique@gmail.com).
