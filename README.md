# Baseline Data Collection

human baselining data collection site with Supabase backend

## Layout

- `hackathon/` contains the static frontend
- `hackathon-backend/` contains the Supabase migrations, Edge Functions, and manifest/seed scripts

## Setup

1. Create a Supabase project.
2. Copy `hackathon-backend/.env.example` into your shell or Supabase secrets and fill in the placeholders.
3. From `hackathon-backend/`, run `supabase link --project-ref <project-ref>` and `supabase db push`.
4. Export a manifest from your Time Horizons task data with `scripts/export_time_horizons_manifest.py`.
5. Generate seed SQL with `scripts/build_seed_sql.py` and apply it to the Supabase database.
6. Deploy the Edge Functions listed in `hackathon-backend/README.md`.
7. Fill in `hackathon/hackathon-config.js` with the public Supabase URL and anon key.
8. Publish `hackathon/` as static files, for example with GitHub Pages.

