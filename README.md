<p align="center"><img src="header.svg" width="100%" alt="Fernando Sanchez — Full-Stack Developer · Linux · Defensive Security"/></p>

<p align="center">
  <a href="https://kapi-liga.com"><img src="https://img.shields.io/badge/Kapitas-live_at_kapi--liga.com-F72585?style=flat-square"/></a>
  <a href="https://github.com/prowler-cloud/prowler/pull/13026"><img src="https://img.shields.io/badge/Prowler-merged_PR_%2313026-4CC9F0?style=flat-square&logo=github&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Colorado_Springs,_CO-open_to_work-7209B7?style=flat-square"/>
  <img src="https://img.shields.io/badge/English_·_Spanish-bilingual-4361EE?style=flat-square"/>
</p>

## About me

I've been programming since I was 15. Today I build and run software that real people use: I'm the sole developer of **[Kapitas](https://kapi-liga.com)**, a live amateur soccer league platform, and I built and shipped the website for a networking and fiber-optics company.

Outside of web apps I run my own Linux servers (automated backups, restore scripts, scripted deploys), and I'm passionate about **defensive security**: I got a fix merged into [Prowler](https://github.com/prowler-cloud/prowler), an open-source cloud security tool, and I built [Centinela](https://github.com/YoshiBigSmoke/centinela), a guard that stops prompt injection before it reaches an AI coding agent.

**Looking for:** IT support, help desk, data center or junior developer roles, in Colorado Springs or remote.

---

## Featured work

### ⚽ Kapitas — league management platform · [kapi-liga.com](https://kapi-liga.com)

Live in production with real leagues, organizers, team captains and players. I'm the only developer: I work with a business partner who brings requirements from league organizers; I plan them, build them, deploy them and support users afterwards.

- Authentication and role-based access (Auth.js, Argon2 password hashing)
- Leagues, teams and matches, with a round-robin fixture generator and schedule-clash validation
- Re-drawing a season that's already live from any matchday without breaking past results
- 133 database migrations shipped while the app stays online
- Six rounds of white-box security review (auth, IDOR, injection, uploads, headers) and a strict Content Security Policy
- Server-side safeguards for minors (age gate, no direct messages for under-18s)

**836 commits** since Aug 2026 · 100+ pages · ~100 API routes · 195 test scripts

`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Vercel` `Cloudflare` · **[Case study →](https://github.com/YoshiBigSmoke/kapitas-case-study)** (source code is private, commercial project)

<sub>Built with an AI-assisted workflow (Claude Code).</sub>

### 🌐 Net Solution & Security — business website · [netsolutionsecurity.com](https://netsolutionsecurity.com)

<p align="center">
  <a href="https://netsolutionsecurity.com"><img src="art/net-solution.jpg" width="62%" alt="Net Solution &amp; Security — desktop"/></a>
  &nbsp;
  <a href="https://netsolutionsecurity.com"><img src="art/net-solution-movil.jpg" width="18%" alt="Net Solution &amp; Security — mobile"/></a>
</p>

Website for a networking, fiber-optic and CCTV installer in Cancún, MX. Design, build and deploy: an app-style mobile UI with a one-tap WhatsApp quote, a static export on shared cPanel hosting, a strict Content Security Policy with HSTS, and a WebP image pipeline.

`Next.js` `React` `TypeScript` `Tailwind CSS` `Apache`

---

## More projects

| Project | What it is | Stack |
|---|---|---|
| **[centinela](https://github.com/YoshiBigSmoke/centinela)** | Prompt-injection quarantine for Claude Code. It checks every tool result before the model sees it, quarantines anything suspicious, alerts you and keeps the original for review. Evaluated against real attack samples. | `Python` `Bash` |
| **[bedrock-community-server](https://github.com/YoshiBigSmoke/bedrock-community-server)** | A self-hosted Minecraft Bedrock server I run in production for a friends' community: custom Python plugins, a declarative season config, automated daily backups with a fail-safe restore script, and scripted deploys. | `Python` `Bash` `Docker` `Linux` |
| **[brinca-ajolote](https://github.com/YoshiBigSmoke/brinca-ajolote)** | A 2D speedrun platformer with deterministic physics, levels written as ASCII text, and a bot that checks every level is beatable before each build. All art and audio are generated from code. | `JavaScript` `Phaser 3` `Vite` `Node.js` |
| **[financial-analyzer](https://github.com/YoshiBigSmoke/financial-analyzer)** | A desktop stock-analysis app with candlestick charts, fundamentals, technical indicators, and 100k Monte Carlo simulations (GBM + GARCH). | `Rust (Tauri)` `React` `Python` `DuckDB` |

## Open source

- **[prowler-cloud/prowler#13026](https://github.com/prowler-cloud/prowler/pull/13026)** · *merged*: fixed a silent false negative in a security check. zizmor renamed a field in its JSON output, so Prowler's GitHub Actions workflow scan skipped every finding and reported **PASS for every repository**. I fixed the parser with a fallback for older versions, turned the silent skip into a logged warning, and added regression tests.

---

## Tech I use

**Languages:** TypeScript · JavaScript · Python · Bash · SQL<br/>
**Web:** Next.js · React · Node.js · Tailwind CSS · Prisma<br/>
**Data:** PostgreSQL · DuckDB · SQLite<br/>
**Infra & ops:** Linux (Arch daily driver) · Docker · Git · Vercel · Cloudflare · DigitalOcean · backups & restores<br/>
**Learning now:** C and Rust (systems programming) · networking and security fundamentals
