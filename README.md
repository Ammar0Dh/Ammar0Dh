# Ammar Al Dhahyani

<a href="https://trave-hub.com"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=38BDF8&vCenter=true&width=560&lines=Solutions+Engineer;AI+Automation+Developer;Full-Stack+Builder;Bilingual+AR%2FEN+products%2C+RTL-first" alt="Solutions Engineer · AI Automation Developer · Full-Stack Builder"></a>

Saudi Arabia · Egypt · Arabic (native) · English (fluent)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ammar_Al_Dhahyani-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ammar-a-9161271b2)
[![Live product](https://img.shields.io/badge/Live_product-trave--hub.com-0F172A?logo=cloudflare&logoColor=white)](https://trave-hub.com)
[![Email](https://img.shields.io/badge/Email-ammar.20122011%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:ammar.20122011@gmail.com)

Engineer who turned almost three years of operations work into working software. I've shipped a live bilingual travel platform, a multi-tenant café-operations SaaS backed by 275+ automated tests, and AI-agent tooling, including a Model Context Protocol server and a multi-agent AWS application that passed review with full marks (120/120). Arabic and English, RTL-first, and comfortable owning a product from database schema to deployment to go-to-market.

## Proof of work

| | |
|:--|:--|
| 🌐 **Live in production** | [trave-hub.com](https://trave-hub.com): bilingual (English/Arabic) travel booking platform on Cloudflare Pages |
| 📣 **Shipped go-to-market** | Four-market campaign (Libya, Pakistan, Turkey, Egypt): videos with ElevenLabs voice-over and 54 scheduled posts on [Instagram](https://www.instagram.com/travehubofficial/) and [TikTok](https://www.tiktok.com/@travehubofficial) |
| ✅ **Tested and CI-gated** | CoffeeOps: 275+ automated tests, 14 schema migrations, staging deploys only on green CI |
| 🎓 **Reviewed** | NovaMart, Udacity Agentic AI Nanodegree capstone: full marks (120/120) |

## What I've built

### 🌍 TraveHub · [trave-hub.com](https://trave-hub.com)

Live bilingual flight, hotel and car booking platform · 2025–2026

<table>
  <tr>
    <td width="50%" align="center"><a href="https://trave-hub.com/en/"><img src="https://raw.githubusercontent.com/Ammar0Dh/Ammar0Dh/main/assets/travehub-en.jpg" alt="TraveHub homepage in English"></a><br><sub>English</sub></td>
    <td width="50%" align="center"><a href="https://trave-hub.com/"><img src="https://raw.githubusercontent.com/Ammar0Dh/Ammar0Dh/main/assets/travehub-ar.jpg" alt="TraveHub homepage in Arabic, right-to-left"></a><br><sub>العربية (RTL)</sub></td>
  </tr>
</table>

- Production site on Cloudflare Pages (custom domain, SSL, CI from GitHub) with full English/Arabic RTL parity on every page
- Integrated affiliate APIs and widgets (Aviasales White Label, Hotellook, DiscoverCars, Travelpayouts); found and fixed a misattributed tracking ID site-wide, restoring commission attribution
- Serverless redirect and pricing endpoints; SEO foundation with GA4, Search Console, sitemap and a canonical-URL policy

<details>
<summary><b>How it's built</b> (click to expand)</summary>

```mermaid
flowchart LR
    A["GitHub repo"] -->|"CI on push"| B["Cloudflare Pages<br/>custom domain + SSL"]
    B --> C["trave-hub.com<br/>English + Arabic (RTL)"]
    C --> D["Serverless endpoints<br/>redirects + pricing"]
    C --> E["Affiliate widgets and APIs<br/>Aviasales, Hotellook, DiscoverCars"]
    E --> F["Travelpayouts tracking"]
    C --> G["GA4 + Search Console<br/>sitemap, canonical URLs"]
```

</details>

### ☕ CoffeeOps · Co-Founder

Multi-tenant café operations SaaS, based in Egypt · 2026 · *private repo, demo on request*

- Tenant onboarding and templated operational checklists for café operators; readings, alerts and notifications in progress
- 14 schema migrations, 275+ automated tests (Vitest), CI on every push, staging deploys of migrations and Edge Functions gated on green CI
- TypeScript monorepo (pnpm workspaces) · Supabase (PostgreSQL, Edge Functions) · Zod · GitHub Actions

<details>
<summary><b>Delivery pipeline</b> (click to expand)</summary>

```mermaid
flowchart LR
    A["TypeScript monorepo<br/>pnpm workspaces + Zod"] -->|"git push"| B["GitHub Actions CI<br/>275+ Vitest tests"]
    B -->|"all green"| C["Staging deploy<br/>DB migrations + Edge Functions"]
    B -->|"any red"| X["Deploy blocked"]
    C --> D["Supabase<br/>PostgreSQL + Edge Functions"]
```

</details>

### 🤖 NovaMart · multi-agent customer support on AWS

Udacity Agentic AI Nanodegree capstone · project review passed with full marks (120/120)

- Specialised agents for triage, resolution and escalation, coordinated by an orchestrator

<details>
<summary><b>Agent architecture</b> (click to expand)</summary>

```mermaid
flowchart TD
    U["Customer request"] --> O
    subgraph AWS
        O["Orchestrator agent"] <--> T["Triage agent"]
        O <--> R["Resolution agent"]
        O <--> E["Escalation agent"]
    end
    O --> A["Reply to customer"]
```

</details>

### 🔌 Gemini MCP server

- Model Context Protocol server exposing Gemini models to agent clients (`ask_gemini`, `list_gemini_models`), with automatic fallback to a lighter model under load

<details>
<summary><b>Request flow</b> (click to expand)</summary>

```mermaid
sequenceDiagram
    participant C as Agent client
    participant S as Gemini MCP server
    participant G as Gemini API
    C->>S: list_gemini_models
    S-->>C: available models
    C->>S: ask_gemini(prompt)
    S->>G: request on primary model
    alt primary model under load
        S->>G: automatic retry on a lighter model
    end
    G-->>S: response
    S-->>C: answer
```

</details>

### 🧭 Safarly · Saudi travel-planning app

- TypeScript app with Arabic/English i18n and AI-generated trip itineraries; moved off Replit to a local Git workflow, keeping 43 commits of history

## GitHub activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ammar0Dh/Ammar0Dh/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Ammar0Dh/Ammar0Dh/output/github-snake.svg">
  <img alt="Animated contribution graph" src="https://raw.githubusercontent.com/Ammar0Dh/Ammar0Dh/output/github-snake.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Ammar0Dh&theme=dark&hide_border=true">
  <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=Ammar0Dh&hide_border=true">
</picture>

## Tech stack

<img src="https://skillicons.dev/icons?i=ts,js,py,nodejs,supabase,postgres,cloudflare,aws,githubactions,git,html,css,vitest&perline=13" alt="TypeScript, JavaScript, Python, Node.js, Supabase, PostgreSQL, Cloudflare, AWS, GitHub Actions, Git, HTML, CSS, Vitest">

- **Languages:** TypeScript / JavaScript · Python · SQL
- **Backend & data:** Node.js · REST APIs · Supabase (PostgreSQL, Edge Functions) · serverless functions (Cloudflare Pages, Netlify) · multi-tenant data modelling
- **AI / LLM:** Claude & Gemini APIs · Model Context Protocol (MCP) · multi-agent orchestration · AWS · n8n
- **Delivery & quality:** Cloudflare Pages · GitHub Actions CI · Vitest · type-checked builds
- **Growth:** GA4 · Google Search Console · technical SEO

## Background

- **BSc Mechanical Engineering**, Cyprus International University, 2023 (Dean's List)
- **Operations and supply-chain engineering in Saudi Arabia, 2024–2026**: automated quotation, costing and reporting workflows with Excel macros
- **Agentic AI Nanodegree**, Udacity, 2026
