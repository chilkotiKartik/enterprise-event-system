<div align="center">

<img src="./assets/hero.svg" width="100%" alt="Project Overview"/>

<a href="https://github.com/chilkotikartik/enterprise-event-system"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=800&color=00FF9C&center=true&vCenter=true&width=780&height=42&lines=Project%20Overview%20%E2%80%94%20Next.js%20%C2%B7%20TypeScript%20%C2%B7%20Tailwind%20CSS%3BA%20full-scale%20enterprise%20platform%20engineered%20for%20large-scale%20event%20operations%2C%20participant%20on...%3BClean%20Architecture%20%C2%B7%20Automated%20Setup%20%C2%B7%20Production%20Ready" alt="Project Overview animated summary"/></a>

<img src="https://img.shields.io/badge/Next.js-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Next.js"/> <img src="https://img.shields.io/badge/TypeScript-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="TypeScript"/> <img src="https://img.shields.io/badge/Tailwind%20CSS-0A0E14?style=flat-square&labelColor=0A0E14&color=00FF9C" alt="Tailwind CSS"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

## Project Overview

A full-scale enterprise platform engineered for large-scale event operations, participant onboarding, automated communications, and AI-assisted workflows. Features integrated client-side FFmpeg for video processing, Groq LLM integration for automated query triage, and PostgreSQL migrations.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Key Features

- **AI-Powered Event Assistance:** Integrated Groq LLM API for automated attendee inquiry resolution and workflow routing.
- **Client-Side Media Processing:** WASM-powered FFmpeg for video transcoding and participant ID proof verification directly in-browser.
- **Enterprise Identity & Data Access:** Supabase SSR with PostgreSQL role-based authorization for event administrators and participants.
- **Progressive Web App (PWA):** Offline capability with service workers and responsive mobile-first views.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Architecture & Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Framework** | Next.js 16 (Turbopack), React 19, TypeScript |
| **Backend & Database** | PostgreSQL (pg), Supabase SSR, Node.js |
| **AI & Media Engine** | Groq SDK (LLM Triage), @ffmpeg/ffmpeg (WASM Video Processing) |
| **UI & Animation** | Tailwind CSS, Framer Motion, Lucide Icons, Next PWA |
| **Email & Services** | Nodemailer, Country-State-City |

<img src="./assets/divider.svg" width="100%" alt=""/>

## Repository Structure

`	ext
enterprise-event-system/
??? app/                    # Next.js App Router (Pages, Layouts, API Routes)
??? docs/                   # API Specifications, Architecture & User Flow Diagrams
??? scripts/                # Utility scripts & icon generators
??? event_participants_migration.sql # Production PostgreSQL migration schema
??? AWS_MIGRATION_GUIDE.md  # Cloud deployment and infrastructure guide
`

<img src="./assets/divider.svg" width="100%" alt=""/>

## Environment Configuration

Create a .env.local or .env file in the root directory:

`nv
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
GROQ_API_KEY=your_groq_api_key
DATABASE_URL=postgresql://user:password@localhost:5432/events_db
SMTP_HOST=smtp.mailgun.org
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
`

<img src="./assets/divider.svg" width="100%" alt=""/>

## Getting Started

### 1. Clone the Repository
`ash
git clone https://github.com/chilkotiKartik/enterprise-event-system.git
cd enterprise-event-system
`

### 2. Install Dependencies
`ash
npm install
`

### 3. Run Development Server
`ash
npm run dev
`

Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Author

**Kartik Chilkoti**
- **GitHub:** [@chilkotiKartik](https://github.com/chilkotiKartik)
- **Email:** [chilkotikartik@gmail.com](mailto:chilkotikartik@gmail.com)

<img src="./assets/divider.svg" width="100%" alt=""/>

<div align="center">
<sub>Engineered with precision by <strong>Kartik Chilkoti</strong> &bull; All rights reserved.</sub>
</div>

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A0E14,50:00B4FF,100:00FF9C&height=115&section=footer&text=PROJECT%20OVERVIEW%20%C2%B7%20KARTIK%20CHILKOTI&fontSize=16&fontColor=E2E8F0&fontAlignY=70&animation=fadeIn" width="100%" alt="Footer"/>

</div>
