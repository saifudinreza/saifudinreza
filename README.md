<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:16697A,100:00F7FF&height=180&section=header&text=Saifudin%20Reza&fontSize=44&fontColor=ffffff&fontAlignY=38&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=800&color=00A8B5&center=true&vCenter=true&width=650&height=45&lines=Full+Stack+Developer;Laravel+%2B+Next.js+%2B+AI-Integrated+SaaS;Open+to+Junior+Software+Engineer+roles" alt="Full Stack Developer, Laravel + Next.js + AI-Integrated SaaS, open to Junior Software Engineer roles"/>

**I build and deploy full-stack web apps: multi-tenant SaaS, real payment gateways, and AI features on live data.**

<a href="https://zare-world-portofolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-00C2CB?style=flat-square&logo=vercel&logoColor=black"/></a>
<a href="https://linkedin.com/in/saifudin-reza-y2003"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
<a href="mailto:donojomi@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>

**Open to Junior Software Engineer roles** · Central Java, Indonesia · Remote or on-site

</div>

<p align="center">
  <a href="https://saifudinreza.github.io/saifudinreza/">
    <img src="./assets/orb-3d.svg" alt="Animated solar system: KasirAI, TrustPay, KostKu, AgentMon and Loka Living as planets orbiting a realistic sun. Click to open the interactive 3D version." width="100%"/>
  </a>
  <br/>
  <sub><b>Click the orb</b> to explore my projects in interactive 3D: drag to rotate, click a planet for details and links.</sub>
</p>

## At a Glance

- **3 full-stack apps deployed and live**: [KasirAI](https://sikasirai.com), [TrustPay](https://trust-pay-blush.vercel.app), [KostKu](https://kostku-app-zeta.vercel.app)
- **End-to-end ownership**: database design, REST API, frontend, payments, Docker, deployment, DNS
- **Payments and AI in live apps**: Midtrans in production mode (per-tenant keys, webhooks) and Groq Llama querying live sales data
- **Dibimbing.id Full Stack Web Development Bootcamp** graduate, score 97.26 (A+)
- **Information Systems** graduate from Universitas Terbuka, building in the evenings alongside a full-time job

## Featured Projects

### KasirAI · AI-Powered Multi-Tenant POS

Point of Sale SaaS for Indonesian SMEs with an AI assistant that answers sales questions in natural language ("produk apa yang paling laku?") from live data.

**[Live: sikasirai.com](https://sikasirai.com)** · **[Repo](https://github.com/saifudinreza/pos-system)**

- Multi-tenant architecture with per-tenant data isolation and per-tenant Midtrans keys
- 36 REST API endpoints, role-based auth (Admin/Cashier) via Laravel Sanctum
- AI sales assistant on Groq Llama 3.3 70B, WhatsApp receipts via Fonnte, real-time stock alerts
- Dockerized Laravel API on Railway (Nginx), Next.js on Vercel, custom domain, GA4

`Next.js 14` `Laravel 11` `MySQL` `Zustand` `Groq Llama 3.3` `Midtrans` `Docker`

### TrustPay · Ledger-Based Digital Wallet

E-wallet where every rupiah is recorded: top up, peer-to-peer transfer, bill payment, and QR payments.

**[Live demo](https://trust-pay-blush.vercel.app)** · **[Repo](https://github.com/saifudinreza/TrustPay)**

- Atomic P2P transfers using DB transactions and `lockForUpdate`, with double-entry ledger rows linked by a transfer code
- Money math with `bcmath`, 6-digit PIN on every transfer and payment, anti-enumeration error messages
- Top up via Midtrans Snap with webhook confirmation, Google OAuth, WhatsApp OTP login
- Ledger export to CSV and printable PDF

`Laravel 13` `PHP 8.4` `React 18` `Vite` `PostgreSQL` `Midtrans` `Docker` `Render`

### KostKu · Boarding House Management SaaS

Dashboard for boarding house owners to manage properties, tenants, and invoices.

**[Live](https://kostku-app-zeta.vercel.app)** · **[Repo](https://github.com/saifudinreza/kostku-app)**

- 9-table schema and 35+ REST API endpoints
- Tenant and invoice tracking, email notifications, analytics charts
- Next.js frontend on Vercel, Laravel API on Render

`Next.js 16` `React 19` `TypeScript` `Tailwind v4` `TanStack Query` `Laravel` `Recharts`

### AgentMon · Approve AI Coding Agent Actions from Your Phone (beta)

Local-first review layer for Claude Code: file changes are held until you review them from your phone, with risk levels, per-hunk diffs, and one-tap rollback instead of blind approvals.

**[Repo](https://github.com/saifudinreza/agentmon)**

- Local daemon receives Claude Code HTTP hooks, bound to `127.0.0.1` only
- Mobile PWA: per-hunk diff review, partial accept or reject with a reason the agent reads, swipe gestures
- Risk levels (low, medium, high) with reasons, plus policy rules to auto-approve clearly safe actions
- Turn review after the agent finishes: recap, combined diff, feedback, and rollback to before the turn
- Layered request checks (Host validation against DNS rebinding, browser request rejection, bearer token auth); logs never record code or commands

`TypeScript` `pnpm workspaces` `PWA` `Vitest` `Claude Code Hooks`

### Loka Living · Furniture E-Commerce (in progress)

Furniture storefront with a warm, eco-inspired design, animated product transitions, and a full checkout flow. Built spec-first from a PRD and technical docs.

**[Repo](https://github.com/saifudinreza/Loka-living)**

`Next.js 14` `TypeScript` `Bun` `Elysia` `Drizzle ORM` `PostgreSQL` `Zustand` `Zod`

### Vexa · Discord Server Assistant Bot (in progress)

Discord bot that runs my gaming community server: member moderation, squad organizing for Mobile Legends sessions, and DM invites.

**[Repo](https://github.com/saifudinreza/z-bot)**

- 17 slash commands: member management (kick, ban, timeout, role, nick) and squad tools (lobby, squad, schedule, invites, stats)
- Queued DM invites and confirmation prompts on destructive actions
- SQLite persistence via better-sqlite3, tests with the Node test runner, runs as a systemd service

`Node.js 22` `discord.js v14` `SQLite` `node:test` `systemd`

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,ts,js,laravel,nextjs,react,tailwind,bun,mysql,postgres,docker,nginx,vercel,git&perline=7" alt="PHP, TypeScript, JavaScript, Laravel, Next.js, React, Tailwind CSS, Bun, MySQL, PostgreSQL, Docker, Nginx, Vercel, Git"/>
</p>

| Area | Tools |
|---|---|
| **Languages** | PHP, TypeScript, JavaScript, SQL |
| **Frontend** | Next.js, React, Tailwind CSS, Zustand, TanStack Query |
| **Backend** | Laravel (Sanctum, REST API), Node.js (Express, discord.js), Bun + Elysia, Drizzle ORM |
| **Database** | MySQL, PostgreSQL, SQLite |
| **Integrations** | Midtrans, Groq API, Google OAuth, Fonnte WhatsApp, Discord API, Claude Code Hooks |
| **DevOps** | Docker, Nginx, Vercel, Railway, Render, systemd, Git |
| **Testing** | Vitest, Node test runner |

## Currently

- Building **AgentMon**, now in beta: review and approve Claude Code actions from your phone
- Building **Vexa**, a Discord bot for my gaming community
- Deepening backend skills with Node.js and Express
- Continuing **Loka Living** on a TypeScript backend (Bun + Elysia + Drizzle)
- Practicing data structures and algorithms

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F7FF,50:16697A,100:0F2027&height=100&section=footer&animation=fadeIn" width="100%"/>
