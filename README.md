<div align="center">

<img src="./public/logo.png" alt="UNNES Lost & Found Logo" width="88" height="88" />

# UNNES Lost & Found

**A verified campus lost-and-found ecosystem combining community reporting, anti-fraud ownership verification, digital handover (BAST), and on-campus runner logistics.**

Built for the **Universitas Negeri Semarang (UNNES)** community.

<p align="center">
  <a href="https://www.unicelostandfound.biz.id/"><strong>Live Demo ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/farhanbaihaqi20/lostandfound/issues">Report Bug</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/farhanbaihaqi20/lostandfound/issues">Request Feature</a>
</p>

<p align="center">
  <a href="https://www.unicelostandfound.biz.id/">
    <img src="https://img.shields.io/website?url=https%3A%2F%2Fwww.unicelostandfound.biz.id%2F&label=Live%20App&style=flat-square" alt="Live App Status" />
  </a>
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite 5" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL%20%26%20Realtime-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="MIT License" />
  </a>
</p>

</div>

---

## Overview

Lost items on university campuses are usually scattered across group chats, social media posts, and manual security logs—making recovery slow and prone to false claims.

**UNNES Lost & Found** solves this with a structured, community-first platform backed by a sustainable campus service model:

- **Trust-first recovery:** Claimants must pass a **Blind Test** against hidden item details before a match is approved.
- **Accountable handovers:** Every completed return is finalized with a dual-party **Digital BAST** (*Berita Acara Serah Terima*) signed by both the owner and the finder (with optional Posko Admin endorsement).
- **Sustainable campus logistics:** Integrated **Campus Runner** pickup-and-delivery ordering bridges community utility with an operational service layer for verified matches.

---

## Key Features

### Community & Discovery
- **Structured Lost & Found Reporting** — Dedicated flows for lost (`hilang`) and found (`temuan`) items with campus building, floor, room, and category metadata.
- **Smart Explore & Priority Sorting** — Filterable catalog with priority ranking so urgent and active reports stay visible.
- **Client-Side Image Compression** — Built-in image compressor paired with Cloudinary CDN uploads for fast, lightweight mobile reporting.
- **In-App Notifications & Dashboard** — Track active reports, claim progress, and match updates from a single personal dashboard.

### Trust, Security & Verification
- **Blind Test Verification** — Finders record hidden details and verification questions stored with database-level protection; claimants answer them before ownership is granted.
- **Dual-Party Digital BAST** — Formal handover record requiring digital signatures (Name & NIM) from both Owner and Finder before a case is marked complete.
- **Claim Objection & Found Reports** — Built-in workflows for contesting claims and reporting matches on existing lost-item posts.
- **Security Hardening** — Supabase Row Level Security (RLS) policies, protected routes, and production HTTP security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).

### Communication & Campus Logistics
- **Real-Time Match Chat** — Direct, match-scoped messaging powered by Supabase Realtime so verified owners and finders can coordinate safely.
- **Campus Runner Service** — On-campus pickup and delivery ordering gated behind verified ownership/matches, managed end-to-end by admins.
- **Finder Bounty / Reward Support** — Optional appreciation tracking for lost-item reports.

### Admin & Superadmin Console
- **Post Moderation** — Review, approve, or reject incoming reports with structured rejection reasons.
- **Claim & Found-Report Verification** — Audit Blind Test scores and approve or decline claims.
- **Runner Order Operations** — Track and fulfill campus pickup/delivery requests.
- **User & Role Management** — Superadmin controls for managing roles and platform safety.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, React Router v6, Lucide React, Canvas Confetti |
| **Backend & Database** | Supabase (PostgreSQL, Authentication, Realtime, Row Level Security) |
| **Media & Storage** | Cloudinary (unsigned client uploads with client-side compression) |
| **Hosting & Security** | Vercel (SPA routing rewrites & HTTP security headers) |

---

## Project Structure

```text
lostandfound/
├── public/                     # Static assets, logo & category images
├── src/
│   ├── components/             # Reusable UI & workflow modals (BAST, BlindTest, RunnerOrder, etc.)
│   ├── contexts/               # AuthContext & DataContext state providers
│   ├── data/                   # Campus buildings & initial reference data
│   ├── lib/                    # Supabase client, storage, sorting & admin services
│   ├── pages/
│   │   ├── admin/              # Admin dashboard, moderation, claims, orders & users
│   │   ├── auth/               # Login & registration pages
│   │   └── ...                 # Landing, Explore, ItemDetail, Report, Messages, Profile
│   ├── App.jsx                 # Application routes & role guards
│   └── main.jsx                # Entry point
├── supabase/
│   ├── schema.sql              # Core PostgreSQL schema & RLS policies
│   └── migrations/             # Incremental database & security migrations
├── .env.example                # Environment variable template
├── vercel.json                 # Production headers & SPA rewrites
└── vite.config.js              # Vite configuration
```

---

## Getting Started

### Prerequisites

- **Node.js** `>= 18.x` and **npm**
- A [Supabase](https://supabase.com/) project
- A [Cloudinary](https://cloudinary.com/) account with an unsigned upload preset

### 1. Clone the repository

```bash
git clone https://github.com/farhanbaihaqi20/lostandfound.git
cd lostandfound
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and fill in your credentials:

```bash
cp .env.example .env
```

```env
# Supabase (Project Settings -> API)
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-publishable-key-here

# Cloudinary (Unsigned Upload Preset)
VITE_CLOUDINARY_CLOUD_NAME=your-cloud-name
VITE_CLOUDINARY_UPLOAD_PRESET=your-unsigned-preset
```

### 4. Set up the database

Run [`supabase/schema.sql`](./supabase/schema.sql) in your Supabase SQL Editor, followed by the SQL migration scripts in [`supabase/`](./supabase/) and [`supabase/migrations/`](./supabase/migrations/) to enable Realtime chat, Runner orders, BAST signatures, and RLS security hardening.

### 5. Start the development server

```bash
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

---

## Deployment

The project is pre-configured for **Vercel** via [`vercel.json`](./vercel.json) (including SPA fallback rewrites and security headers):

1. Import `farhanbaihaqi20/lostandfound` into Vercel.
2. Add the environment variables from `.env.example`.
3. Deploy — Vite outputs the production bundle to `dist/`.

---

## Core Team

Built with care by:

<table>
  <tr>
    <td align="center" width="220">
      <a href="https://github.com/farhanbaihaqi20">
        <img src="https://github.com/farhanbaihaqi20.png?size=96" width="72" style="border-radius:50%" alt="Farhan Baihaqi" /><br />
        <sub><b>Farhan Baihaqi</b></sub>
      </a><br />
      <sub>Co-Creator · Full-Stack & Architecture</sub><br />
      <sub><a href="https://github.com/farhanbaihaqi20">@farhanbaihaqi20</a></sub>
    </td>
    <td align="center" width="220">
      <a href="https://github.com/Damnielll">
        <img src="https://github.com/Damnielll.png?size=96" width="72" style="border-radius:50%" alt="Daniel Kristiawan" /><br />
        <sub><b>Daniel Kristiawan</b></sub>
      </a><br />
      <sub>Co-Creator · Frontend & Mobile UI/UX</sub><br />
      <sub><a href="https://github.com/Damnielll">@Damnielll</a></sub>
    </td>
  </tr>
</table>

---

## Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feat/amazing-feature`)
3. Commit your changes (`git commit -m "feat: add amazing feature"`)
4. Push to the branch (`git push origin feat/amazing-feature`)
5. Open a Pull Request

---

## License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for more information.

You are free to use, modify, fork, and build commercial projects on top of this codebase, provided that the original copyright notice and license attribution to **Farhan Baihaqi & Daniel Kristiawan** are preserved.
