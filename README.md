# Community Alert Hub

AI-powered community issue reporting and environmental monitoring platform for citizens to report local problems, visualize them on an interactive map, and track resolution progress.

Built for **Samsung Solve for Tomorrow** competition prototype.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15 (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| Backend | Supabase (PostgreSQL, Auth, Storage) |
| Map | Leaflet + OpenStreetMap |
| AI | Google Gemini Vision API |
| i18n | next-intl (Thai default, English) |
| Deployment | Vercel |

## Features (MVP)

- **Authentication** — Email + Google OAuth, role-based access (Citizen, Moderator, Administrator)
- **Report Issue** — Photo upload, GPS location, category, severity, AI image analysis
- **Interactive Map** — Marker clustering, filters, heatmap view, severity-colored markers
- **Issue Management** — Admin dashboard for review, approve, status changes, resolution notes
- **Analytics** — Charts (pie, bar, trend), environmental metrics, CSV/PDF export
- **Leaderboard** — Community contribution rankings
- **Notifications** — In-app notifications on status changes
- **PWA** — Offline form submission with auto-sync
- **Dark Mode** — System-aware theme toggle
- **Multi-language** — Thai (default) + English

## Project Structure

```
community-alert-hub/
├── src/
│   ├── app/                    # Next.js App Router pages & API routes
│   │   ├── api/                # AI, analytics, export, notifications
│   │   ├── admin/              # Admin dashboard
│   │   ├── analytics/          # Analytics dashboard
│   │   ├── auth/callback/      # OAuth callback
│   │   ├── leaderboard/        # Community rankings
│   │   ├── login/ & register/  # Authentication
│   │   ├── map/                # Interactive map
│   │   ├── my-reports/         # User reports
│   │   ├── profile/            # User profile
│   │   └── report/             # Report issue form
│   ├── components/
│   │   ├── admin/              # Admin dashboard, before/after
│   │   ├── analytics/          # Charts, stats cards
│   │   ├── layout/             # Header, footer, theme
│   │   ├── map/                # Leaflet map, filters
│   │   ├── reports/            # Report form, cards, badges
│   │   └── ui/                 # shadcn/ui components
│   ├── hooks/                  # Auth, geolocation, offline, toast
│   ├── i18n/                   # Internationalization config
│   ├── lib/                    # Supabase, Gemini, utils, constants
│   └── types/                  # TypeScript type definitions
├── messages/                   # th.json, en.json translations
├── supabase/
│   ├── migrations/             # Database schema SQL
│   └── seed.sql                # Demo data
└── public/                     # PWA manifest, icons
```

## Quick Start

### 1. Install Dependencies

```bash
npm install
```

### 2. Set Up Supabase

1. Create a project at [supabase.com](https://supabase.com)
2. Go to **SQL Editor** and run `supabase/migrations/001_initial_schema.sql`
3. Go to **Storage** → Create bucket `report-images` (public)
4. Go to **Authentication** → Enable Email and Google providers
5. For Google OAuth: add credentials in Google Cloud Console, set redirect URL to `https://<project>.supabase.co/auth/v1/callback`

### 3. Environment Variables

Copy `.env.example` to `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
GEMINI_API_KEY=your-gemini-api-key
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Get Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

### 5. Set Admin Role

After registering, promote a user in Supabase SQL Editor:

```sql
UPDATE profiles SET role = 'administrator' WHERE email = 'your@email.com';
```

## Deployment (Vercel)

1. Push code to GitHub
2. Import project in [Vercel](https://vercel.com)
3. Add all environment variables from `.env.example`
4. Set `NEXT_PUBLIC_APP_URL` to your Vercel domain
5. Update Supabase Auth redirect URLs:
   - Site URL: `https://your-app.vercel.app`
   - Redirect: `https://your-app.vercel.app/auth/callback`
6. Deploy

```bash
npm run build
```

## API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/api/ai/analyze` | POST | Gemini Vision image analysis |
| `/api/analytics` | GET | Dashboard analytics data |
| `/api/export/csv` | GET | Export reports as CSV |
| `/api/export/pdf` | GET | Export reports as PDF |
| `/api/notifications` | GET/PATCH | User notifications |
| `/api/reports/sync-offline` | POST | Sync offline reports |

## Database Schema

- **profiles** — User profiles with roles and contribution scores
- **reports** — Issue reports with AI analysis fields
- **status_history** — Audit trail of status changes
- **notifications** — In-app notifications
- **environmental_metrics** — Aggregated environmental data

## Color Palette

| Token | Hex | Usage |
|-------|-----|-------|
| Primary | `#0F172A` | Headers, navigation |
| Secondary | `#2563EB` | Buttons, links |
| Success | `#22C55E` | Resolved, low severity |
| Warning | `#F59E0B` | Medium severity |
| Danger | `#EF4444` | Critical severity |

## PWA Icons

Replace `public/icon-192.png` and `public/icon-512.png` with your app icons. Use `public/icon.svg` as a reference.

## License

MIT — Samsung Solve for Tomorrow 2026
