<p align="center">
  <a href="https://pumps-rho.vercel.app"><img src="docs/images/banner.webp" alt="PUMPS, a gym journal. Log it once, even with no signal. See your strength grow and train with friends. Five modes: Standard, Monk, Revenge, Winter and Happy." width="100%"></a>
</p>

PUMPS is a gym journal for people who keep score. You log a workout as you train, watch your lifts climb, and see where you stand against your friends. If the gym has no signal, your workout is kept on your phone and sent when you're back online.

**[Open the app](https://pumps-rho.vercel.app)**

## What it does

| | |
|---|---|
| **Workouts** | Log sets as you go. A refresh or crash doesn't lose the session, and deleted workouts can be recovered |
| **Progress** | Heaviest weight, estimated one-rep max, weekly volume and which muscles you train |
| **Dashboard** | Your streak, your history, and how ready you are to train, based on recent load |
| **Food** | Calories and macros by meal, with a photo scan |
| **Journal** | Daily and weekly notes, mood and energy, with AI suggestions |
| **Friends** | Squads, competitions and leaderboards, overall and for each exercise |
| **Photos** | Private progress pictures, opened through links that expire |
| **Your data** | Download everything as CSV or JSON |

Pick a mode and the whole app changes colour and mood with you: Standard, Monk, Revenge, Winter or Happy.

## How it's built

```mermaid
flowchart LR
  A["Your phone"] -->|online| C["Supabase<br/>your rows only"]
  A -->|no signal| B["Waiting list<br/>on the device"]
  B -->|back online| C
  C --> D["One set of sums<br/>metrics.ts"]
  D --> E["Dashboard, progress<br/>and profile"]
  A --> F["AI routes<br/>signed in, limited, checked"]
```

- **Every number comes from one place.** Volume, one-rep max, streaks and readiness are worked out in [`src/lib/metrics.ts`](src/lib/metrics.ts), so two screens can't disagree. It has 31 tests.
- **Your rows are yours.** The database checks who is asking on every user table.
- **AI is kept on a lead.** Its answers must match a fixed shape before they're used, and free accounts get 15 requests a day.

Made with Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query, Supabase and DeepSeek.

## Run it

You need [Bun](https://bun.sh) and a [Supabase](https://supabase.com) project.

```bash
git clone https://github.com/francisreubenr-rvu/pumps.git
cd pumps
bun install
```

Create `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-key>
SUPABASE_SERVICE_ROLE_KEY=<service-role-key>   # server only
DEEPSEEK_API_KEY=<key>                         # optional, for the AI features
# DEEPSEEK_VISION_MODEL=<model>                # optional, for the food scan
# NEXT_PUBLIC_SITE_URL=https://your-domain     # optional, for link previews
```

Set up the database, then start the app at `http://localhost:3000`:

```bash
supabase link --project-ref <ref>
supabase db push
bun dev
```

| Command | What it does |
|---|---|
| `bun test` | Runs the tests for the numbers |
| `bun run lint` | Checks the code |
| `bun run build` | Makes a production build |
| `supabase test db` | Tests who can see which rows, on a local database |

> [!NOTE]
> If your database was set up before these migrations were tracked, mark the ones you already have first: `supabase migration repair --status applied 00001 0000N`.

A push to `main` goes live on Vercel. Apply new migrations at the same time.

## Files

```text
src/app/          one folder per page, and the API routes
src/components/   interface parts and charts
src/lib/          numbers, offline queue, AI, data access
supabase/         database migrations and tests
docs/             the roadmap
DESIGN.md         the design language
```

[docs/WORLD_CLASS_ROADMAP.md](docs/WORLD_CLASS_ROADMAP.md) has the build history and what comes next. The `/rebuild` page shows the design system.
