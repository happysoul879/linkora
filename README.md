# LINKORA

A responsive link-in-bio page builder powered by Supabase.

## Features
- Email/password sign-up and sign-in
- Profile editor with username, display name, bio and theme
- Add, remove and reorder links
- Avatar uploads to Supabase Storage
- Public profile routes at `/@username`
- Mobile-friendly responsive layout

## Backend
This app uses the Supabase project configured in `index.html` with its **publishable** key. A publishable key is intended for browser use; never put a Supabase service-role or secret key in this repository.

Tables and bucket expected:
- `public.profiles`
- `public.links`
- Storage bucket `linkora-avatars`

Row Level Security must remain enabled with owner-scoped write policies. Public visitors should only be able to read profiles and active links.

## Deploy
The repository is configured for Vercel. Every push to `main` should trigger a deployment after the Vercel Git integration is connected.
