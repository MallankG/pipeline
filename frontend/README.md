# Unified ETL Frontend

Next.js 14 app for the Unified ETL platform. See the [main README](../README.md) for full setup.

## Pages

- `app/(public)/`: landing page and sign in (Supabase Auth)
- `app/(app)/dashboard`: your datasets
- `app/(app)/datasets/`: create a dataset, manage versions, curate, EDA, final export, query
- `app/(app)/connectors`: register source URIs
- `app/(app)/label`: label assets by hand
- `app/(app)/query`: ask questions about your data in plain English
- `app/(app)/profile/team`: team page (UI only for now)

`components/` holds the API client, Supabase session helpers, the job WebSocket hook and shared UI.

## Run

```bash
cd frontend
cp .env.local.example .env.local   # then fill in the values
npm install
npm run dev
```

Needed variables: `NEXT_PUBLIC_API_BASE`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
