# TutorSetu
**घर की पढ़ाई, मज़बूत नींव।**

Next.js starter for an education marketplace connecting parents, students, tutors and institutes.

## Run locally
Requires Node.js 20.9+.
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open http://localhost:3000.

The visual starter pages work without Supabase. Login, registration submission, live listings, dashboards and database operations are not yet connected. Add and test Supabase authentication, server-side authorization and Row Level Security before storing real user data.

## Deploy
Push to GitHub and import the repository into Vercel. Add the environment variables from `.env.example` in Vercel project settings.

Never commit `.env.local`, passwords, service-role keys or private user documents.
