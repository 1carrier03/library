# Pocket Shelf Library

A library application built with React, TypeScript, TanStack Start, and Supabase.

## Local development

Use Bun (the repository includes `bun.lock`):

```sh
bun install --frozen-lockfile
cp .env.example .env
# Fill in the Supabase values in .env
bun run dev
```

Run checks before deployment:

```sh
bun run build
bun run lint
bun run test
```

## Deploy to Vercel without Lovable

This app is a server-rendered TanStack Start application using Nitro. Connect this GitHub repository to Vercel and use the repository root as the project root. Vercel should detect the TanStack Start/Nitro application; keep the build command as `bun run build` (or `vite build`) and leave the output directory unset so Nitro's Vercel integration can produce the server and asset output. Use Node.js 22 or newer and Bun for dependency installation.

In Vercel **Project Settings → Environment Variables**, set the following for Production and Preview (use values from a Supabase project you control):

- `SUPABASE_URL` — Supabase project URL, e.g. `https://<project-ref>.supabase.co`
- `SUPABASE_PUBLISHABLE_KEY` — Supabase publishable/anon key (not a service-role key)
- `VITE_SUPABASE_URL` — same Supabase project URL; this is included in the browser build
- `VITE_SUPABASE_PUBLISHABLE_KEY` — same publishable/anon key; this is included in the browser build

The `VITE_` variables are public and must never contain a service-role key or other secret. Redeploy after changing environment variables. For local work, copy `.env.example` to `.env` and provide the same values. Do not commit populated `.env` files.

Before switching away from Lovable's hosted backend, provision/migrate the Supabase schema, functions, triggers, RLS policies, auth settings, and private storage buckets in your own Supabase project. Configure the Supabase Auth **Site URL** and allowed redirect URLs for both your Vercel production domain and any preview domains you use. Configure Google OAuth redirect URLs in both Supabase and Google Cloud Console. Then smoke-test signup/sign-in, Google OAuth, catalog, book loans, librarian permissions, private covers/PDFs, and the contact form on the deployed site.

After the first Vercel deployment, add the production domain in Supabase Auth's allowed redirect URLs and test a fresh sign-in and a page refresh while signed in. If the deployment fails, inspect the Vercel build log first; a static output-directory override or missing Supabase environment variables are common causes.
