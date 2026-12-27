# Pedro Henrique Quadro

I'm a software and AI engineer in Brazil (UTC-3). I build products end to end, from the Postgres schema to the screen people use, and I stay to run them.

- **In production today:** AI agents that qualify leads and book meetings on WhatsApp and Instagram (300+ leads a day across clients at peak), plus the logins and ad integrations of [Starhash](https://starhash.ai), a platform that licenses creators' likeness for generative AI.
- **Built alone:** a multi-tenant CRM with 20 client companies kept apart by row-level security, 862 commits.
- **Merged upstream:** Supabase, Mongoose, Kestra, Hono, better-auth, QuestDB, mcp-go, postgres.js and psycopg.

[Portfolio](https://dev.pedroquadro.com) · [LinkedIn](https://www.linkedin.com/in/pedrohenriquequadro) · [Email](mailto:pluspedrohenrique@gmail.com)

<a href="https://dev.pedroquadro.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/PedroHenrique0713/PedroHenrique0713/main/profile/neofetch/dark.svg">
    <img alt="A Fedora terminal running neofetch, with Pedro's stack, open source work and live GitHub numbers." src="https://raw.githubusercontent.com/PedroHenrique0713/PedroHenrique0713/main/profile/neofetch/light.svg">
  </picture>
</a>

## Open source, the parts worth reading

**Kestra: execution logs that don't fit in memory.** Downloading a log held the whole file in memory about three times over. My first version used a temporary file, the maintainer preferred streaming, and the reworked one [was merged](https://github.com/kestra-io/kestra/pull/20948). Following a live log had the same problem. There I showed that a bounded buffer would drop lines, and [read it page by page instead](https://github.com/kestra-io/kestra/pull/21929): on 50,000 lines, retained memory went from 65 MB to 1.7 MB. The maintainers kept that approach and took it over for the release. On the way I found a paging bug that skipped log lines on H2, [fixed with me as co-author](https://github.com/kestra-io/kestra/pull/23678).

**Supabase: a channel name with an accent corrupted the message.** One side counted characters and the other counted bytes, so everything worked in plain English and broke on `ã` or an emoji, with no error. [Merged](https://github.com/supabase/supabase-js/pull/2516) with a test that fails without the fix.

**Mongoose: a typo could empty a whole list.** With `strictQuery` on, Mongoose dropped field names it didn't know from a `$pull` condition. `{ skuu: 'a' }` became `{}`, which matches everything, so every item was removed with no error. Now [the condition stays as written](https://github.com/Automattic/mongoose/pull/16945) and a typo matches nothing. Merged the same day.

**psycopg: a NULL that Python refused to read.** Postgres writes a composite with a single NULL field as `()`, the same text as a composite with no fields. I [fixed the loader](https://github.com/psycopg/psycopg/pull/1589) that knows how many fields to expect and left alone the one that can't know.

[Everything merged](https://github.com/search?q=author%3APedroHenrique0713+is%3Apr+is%3Amerged+-user%3APedroHenrique0713+-user%3Arevive360+-user%3Astarhash-ai+-user%3AStarhash-LTDA+-user%3ASOLABS-ORG&type=pullrequests) · [in review](https://github.com/search?q=author%3APedroHenrique0713+is%3Apr+is%3Aopen+-user%3APedroHenrique0713+-user%3Arevive360+-user%3Astarhash-ai+-user%3AStarhash-LTDA+-user%3ASOLABS-ORG&type=pullrequests)

## Production work

The code is private, so here is the problem and what I decided.

**AI agents on WhatsApp and Instagram.** Meta can deliver the same message twice, in parallel, milliseconds apart. Checking for duplicates in memory misses that, so the check lives outside the running flow. When a conversation leaves what the agent should handle, a person takes over instead of the model guessing.

**Starhash.** Google, YouTube, TikTok and Instagram login, each approved in that platform's review. I replaced Keycloak with a smaller in-house token layer, connected the ad accounts on Meta, TikTok and Google, and added a deploy step that refuses to ship when a production secret is missing or reused. 800+ commits since June 2026.

**A password vault the server can't read.** Built for an agency's team: the server stores only encrypted data, and the key exists only in the person's browser. Removing someone from a team area cuts their access right away.

## Tube360

A native YouTube app for the Xbox 360, written in C++. It decodes video on the console's own 2005 processor, up to 720p60, with no PC involved, and signs in with your account through a TV code. The code is source-available, and the part that talks to YouTube is private. [Repository and downloads](https://github.com/revive360/tube360)

It lives in [Revive360](https://github.com/revive360), a homebrew organization I run for the console, with an MIT-licensed [devkit](https://github.com/revive360/devkit) for anyone who wants to build their own app.

## Other things I built

- **[Kostria](https://kostria.com.br):** shows how much a company spends on AI by project, model and person. CLI and SaaS, in Python, FastAPI and Postgres.
- **[claude-dongle](https://github.com/PedroHenrique0713/claude-dongle):** desktop monitor for Claude Code usage limits, with a forecast of when you'll run out.
- **BodyWay:** personal trainer app in Flutter and Supabase, on [Google Play](https://play.google.com/store/apps/details?id=com.bodyway.app) and the [App Store](https://apps.apple.com/br/app/body-way/id6762882978).

I speak Portuguese and work in English.
