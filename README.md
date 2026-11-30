# My Wiki

A responsive documentation wiki hosted on GitHub Pages and powered by Supabase Auth + Postgres.

## Features
- Wiki dashboard, category navigation, page search, and page outline
- Markdown page creation, editing, and deletion for administrators
- Shared pages/categories stored in Supabase
- Email/password registration, sign-in, and password reset
- Public read-only browsing; admin-only changes enforced by Supabase RLS
- Responsive layout

## Publish
1. Open repository **Settings → Pages**.
2. Set **Build and deployment → Source** to **GitHub Actions**.
3. The included workflow deploys on every push to `main`.
4. Wait for the deployment, then use the URL displayed in Settings → Pages.

## Supabase
The frontend uses the public publishable key in the single-page app. It is intended for browser use. Never add a service-role or secret key to this repository.

In Supabase Auth → URL Configuration, set the Site URL and add the GitHub Pages URL to Redirect URLs, e.g. `https://jayfrostx.github.io/Personal-Wiki/**`. Configure email confirmation and SMTP to your preference.

## Accounts and roles
- Regular users register themselves from the Sign in → Create account flow.
- Admin accounts must be inserted into the private `admin_allowlist` before registration. Email and username must match the allowlist; the database assigns the admin role and ID.
- Use the **Admin** button to sign in with the allowlisted email/password and the exact username/ID pair (e.g. `JayFrost, 1210`).
- Visitors and regular users can read published Wiki pages. Only admins can modify pages/categories; RLS is the security boundary.

## Important
- This repository contains only the publishable key. Do not place a Supabase service-role key in browser code.
- The first admin sign-in seeds four starter categories if none exist.
- Back up important content regularly; database backups and your own JSON export process are recommended.
