<div align="center">

<img src="./public/logo.png" alt="UNNES Lost & Found Logo" width="88" height="88" />

# UNNES Lost & Found

Campus lost-and-found web app for **Universitas Negeri Semarang (UNNES)** with ownership verification (Blind Test), digital handover records (BAST), real-time chat, and on-campus runner delivery.

<p align="center">
  <a href="https://www.unicelostandfound.biz.id/"><strong>Live Site ↗</strong></a>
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

## About

Lost items on campus usually end up scattered across WhatsApp groups, Instagram stories, or paper logs. Finding them takes too long, and proving who actually owns a found item is often messy.

We built **UNNES Lost & Found** to put everything in one place, combining a free community board with a practical campus service:

- **Verified claims:** Anyone claiming a found item has to pass a **Blind Test** based on hidden details submitted by the finder.
- **Digital BAST (*Berita Acara Serah Terima*):** A return is only marked complete after both the owner and finder sign the digital handover form (with optional Posko Admin confirmation).
- **Campus Runner:** Verified owners can request on-campus pickup and delivery directly through the app.

---

## Features

### Community & Reporting
- **Lost & Found Posts:** Separate forms for lost (`hilang`) and found (`temuan`) items with UNNES building, floor, room, and category fields.
- **Search & Priority Sorting:** Filter items by category, status, or location, with active and urgent posts ranked first.
- **Client-Side Image Compression:** Compresses photos in the browser before uploading to Cloudinary so mobile uploads stay fast.
- **User Dashboard & Notifications:** Keep track of your reports, claim statuses, and match updates in one view.

### Verification & Security
- **Blind Test:** Finders set private verification questions and hidden details protected at the database level. Claimants must answer them before getting matched.
- **Dual-Party Digital BAST:** Requires digital sign-off (Full Name and NIM) from both owner and finder to close a case.
- **Claim Objections & Found Reports:** Supports disputing suspicious claims and reporting matches on existing lost-item posts.
- **Hardened Backend & Headers:** Uses Supabase Row Level Security (RLS), route guards, and production HTTP security headers via `vercel.json`.

### Messaging & Campus Runner
- **Real-Time Chat:** Private chat room per verified match using Supabase Realtime.
- **Runner Pickup & Delivery:** Order an on-campus runner to pick up and deliver verified items, managed through the admin orders panel.
- **Optional Bounty:** Owners can attach a reward amount to lost-item listings.

### Admin Panel
- **Post Moderation:** Approve or reject submitted reports with custom rejection reasons.
- **Claim & Found-Report Review:** Check Blind Test answers and approve or reject ownership claims.
- **Runner Orders:** Manage and update status for campus delivery requests.
- **User Management:** Superadmin controls for user roles and moderation.

---

## Tech Stack

| Layer | Stack |
| :--- | :--- |
| **Frontend** | React 18, Vite 5, React Router v6, Lucide React, Canvas Confetti |
| **Backend & DB** | Supabase (PostgreSQL, Auth, Realtime, Row Level Security) |
| **Media Storage** | Cloudinary (unsigned uploads with client-side compression) |
| **Deployment** | Vercel (SPA rewrites and security headers) |

---

## Project Structure

```text
lostandfound/
├── public/                     # Logo, favicon, and category images
├── src/
│   ├── components/             # UI components & modals (BAST, BlindTest, RunnerOrder, etc.)
│   ├── contexts/               # AuthContext and DataContext
│   ├── data/                   # UNNES building list and initial data
│   ├── lib/                    # Supabase client, Cloudinary upload, sorting & admin helpers
│   ├── pages/
│   │   ├── admin/              # Admin dashboard, moderation, claims, orders & users
│   │   ├── auth/               # Login and register pages
│   │   └── ...                 # Landing, Explore, ItemDetail, Report, Messages, Profile
│   ├── App.jsx                 # App routes and auth/admin guards
│   └── main.jsx                # Entry point
├── supabase/
│   ├── schema.sql              # Base PostgreSQL schema and RLS policies
│   └── migrations/             # Incremental SQL migrations
├── .env.example                # Environment variable template
├── vercel.json                 # Vercel headers and SPA routing
└── vite.config.js              # Vite config
```

---

## Local Setup

### Prerequisites

- Node.js `18+` and npm
- A [Supabase](https://supabase.com/) project
- A [Cloudinary](https://cloudinary.com/) account with an unsigned upload preset

### 1. Clone the repo

```bash
git clone https://github.com/farhanbaihaqi20/lostandfound.git
cd lostandfound
```

### 2. Install dependencies

```bash
npm install
```

### 3. Set up environment variables

Copy `.env.example` to `.env` and fill in your keys:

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

### 4. Initialize the database

Run [`supabase/schema.sql`](./supabase/schema.sql) in the Supabase SQL Editor, then apply the migration files in [`supabase/`](./supabase/) and [`supabase/migrations/`](./supabase/migrations/) to set up Realtime chat, Runner orders, BAST signatures, and RLS policies.

### 5. Run the app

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

This repo is configured for **Vercel** via [`vercel.json`](./vercel.json):

1. Import `farhanbaihaqi20/lostandfound` in Vercel.
2. Add the environment variables from `.env.example`.
3. Deploy (Vite outputs the production build to `dist/`).

---

## Team

<table>
  <tr>
    <td align="center" width="240">
      <a href="https://github.com/farhanbaihaqi20">
        <img src="https://github.com/farhanbaihaqi20.png?size=96" width="72" style="border-radius:50%" alt="Farhan Baihaqi" /><br />
        <sub><b>Farhan Baihaqi</b></sub>
      </a><br />
      <sub>Full-Stack & Architecture</sub><br />
      <sub><a href="https://github.com/farhanbaihaqi20">@farhanbaihaqi20</a></sub>
    </td>
    <td align="center" width="240">
      <a href="https://github.com/Damnielll">
        <img src="https://github.com/Damnielll.png?size=96" width="72" style="border-radius:50%" alt="Daniel Kristiawan" /><br />
        <sub><b>Daniel Kristiawan</b></sub>
      </a><br />
      <sub>Frontend & Mobile UI</sub><br />
      <sub><a href="https://github.com/Damnielll">@Damnielll</a></sub>
    </td>
  </tr>
</table>

---

## Contributing

Pull requests and bug reports are welcome.

1. Fork the repository
2. Create your branch (`git checkout -b feat/your-feature`)
3. Commit your changes (`git commit -m "feat: add your feature"`)
4. Push to your branch (`git push origin feat/your-feature`)
5. Open a Pull Request

---

## License

MIT License. See [`LICENSE`](./LICENSE) for details.

You are free to use, fork, modify, and use this codebase commercially as long as you keep the copyright and license attribution to **Farhan Baihaqi & Daniel Kristiawan**.
