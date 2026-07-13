# Hey, I'm Pedro Paulo 👋

**AI-native builder · I ship production software by directing Claude Code agents**

Let me be precise about what I do, because it matters: **I do not hand-write code.** I architect the system, direct the agents, audit what comes back, and own it in production. I never studied computer science and I have never typed a line of code from memory.

Everything below was built that way. It is all running, some of it is making money for the people who paid for it, and every number is one click from being checked.

First commit **25 November 2025** (Antigravity + Gemini 3 Pro). Moved to **Claude Code on 11 January 2026**. Before this, five years fully remote for a **Swedish esports platform**, supporting players worldwide and running official Valve tournaments, including regional qualifiers for The International.

**[Portfolio](https://pedropauloai.vercel.app)** · **[LinkedIn](https://linkedin.com/in/pedropauloai)** · **[YouTube](https://www.youtube.com/@pedropauloai)**

## 📊 By the numbers

| | |
|---|---|
| Public commits | **1,724** |
| Merged pull requests | **348** |
| Public repositories | **5** |
| Months writing code | **8** |

Every change ships on a branch, through a pull request, with CI green before merge. Zero direct pushes to main.

## 🛠 What I build

**[claude-agent-monitor](https://github.com/pedropauloai/claude-agent-monitor)** · [npm](https://www.npmjs.com/package/claude-agent-monitor)
Real-time observability and sprint tracking for Claude Code agents. I built it because when my agents failed I could not see why, and I refuse to run production systems I cannot observe. *(pnpm monorepo across 5 packages, Express + SQLite (WAL), Server-Sent Events, zero-dependency CLI, TypeScript strict)*

**[formuladota-v2](https://github.com/pedropauloai/formuladota-v2)**
Community platform in production for the competitive Dota 2 scene. Proprietary ranking and MMR engine, skill-based lobby matchmaking, Discord and Steam bots, 46 PostgreSQL migrations. It is the grown-up version of a scrappy Python lobby bot I built with an LLM before I had ever shipped anything: same problem, better tools. *(Next.js 16, React 19, Supabase)*

**[quanto-sobra](https://github.com/pedropauloai/quanto-sobra)**
Consumer fintech. An AI financial assistant that lives inside WhatsApp, with a PWA companion. Users log money by text, voice note or a photo of a receipt; a Gemini multimodal pipeline parses and categorises each entry, with Zod validation on every model response and an idempotency layer on the webhook. Open-finance bank aggregation via Pluggy. Built for gig workers: people who earn money but never see where it goes.

**[viralshop](https://github.com/pedropauloai/viralshop)**
SaaS that generates TikTok Shop content with AI. Full Google Gemini pipeline (scripts, images, video). 542 commits, 186 pull requests. I ran a security audit against my own code and closed every critical and high finding, including an HMAC signature validation that was missing on the payment webhook. *(Next.js 16, Express 5, Supabase, Mercado Pago)*

## 🏆 Client work

- **Dotaflix** — inherited a product where the previous developer had stalled for four months. Migrated the legacy **Laravel 12 + MySQL** system to **Next.js 16 + Supabase** over a single weekend, including a bcrypt hash import that preserved every existing login, and a full admin rebuild. **220 commits + 92 merged PRs.** The client is live on it today.
- **Butique das Meias** — full e-commerce (storefront, checkout, order tracking, admin, invoicing, WhatsApp bot) for a medical-socks brand, **live in ~2 days**.
- **Cross-border mentoring** — clients in Belgium and Angola shipping their own products: lead dashboards, a fleet app, a trading bot.

## 🧠 How I work — a "second brain"

Spec-driven: PRD → spec → sprint → MVP. Architectural decisions get written down. Every change goes through a branch and a pull request with CI, even when I am the only one reading it.

Context lives in a **second brain in Obsidian** wired into Claude Code: a connected vault of clients, decisions, prompts and playbooks that the AI reads and updates every session, so context compounds instead of getting lost. That memory layer is what lets me ship client work solo and fast.

## ⚙️ Tech

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Mercado Pago](https://img.shields.io/badge/Mercado%20Pago-00B1EA?style=for-the-badge&logo=mercadopago&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=for-the-badge&logo=obsidian&logoColor=white)

These are the stacks of the systems I have shipped, not self-reported skill levels. I direct agents to build in them; I do not type them from memory.

**Honest gaps:** no classical machine learning, no transformer internals, no AWS, no Kubernetes, no Go.

---

**Open to remote roles worldwide.** 📬 pedropauloaitech@gmail.com
