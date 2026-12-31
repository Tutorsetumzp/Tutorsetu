# TutorSetu
**घर की पढ़ाई, मज़बूत नींव।**

TutorSetu is a city-first education marketplace starter project for parents, students, teachers, tutors and institutes.

> **Status:** This is a frontend starter foundation. Homepage and informational pages are implemented. Authentication, saved registrations, live tutor listings, messaging, payments and protected dashboards are not yet implemented. Do not collect real student or teacher data until the missing backend and security features are completed.

## 1. Included features
- Responsive homepage, shared header and footer.
- Find Tutors, Courses and Institutes page previews.
- Become a Tutor form preview.
- Login and registration page previews.
- Student/Parent, Teacher, Institute and Admin dashboard previews.
- About, Contact, Privacy and Terms pages.
- TypeScript configuration and initial Supabase client.
- Starter SQL schema and security-policy TODO file.

## 2. Technology
- Next.js 15, React 19, TypeScript
- Tailwind CSS 4
- Supabase (planned authentication and PostgreSQL database)
- GitHub (source code)
- Vercel (deployment)

## 3. Requirements
Install Node.js 20.9 or newer. npm is included with Node.js. Git and Visual Studio Code are recommended.

Check installation:
```bash
node -v
npm -v
```
Download Node.js: https://nodejs.org/

## 4. Run locally
1. Extract `TutorSetu_Starter_Project.zip`.
2. Open the extracted `TutorSetu` folder in VS Code or terminal.
3. Install packages:
```bash
npm install
```
4. Create `.env.local` from `.env.example`.

Windows PowerShell:
```powershell
Copy-Item .env.example .env.local
```
macOS/Linux:
```bash
cp .env.example .env.local
```
5. Start the development server:
```bash
npm run dev
```
6. Open http://localhost:3000. Keep the terminal open while testing. Stop the server with `Ctrl + C`.

Create and test a production build:
```bash
npm run build
npm run start
```

## 5. Supabase configuration
The visual frontend can run without Supabase credentials. To prepare Supabase:

1. Create a project at https://supabase.com/.
2. Find the Project URL and public/publishable client key in project API settings.
3. Add them to `.env.local`:
```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_PUBLIC_CLIENT_KEY
```
4. Restart the development server.

The current code only initializes a Supabase client. It does not yet implement sign-up, sign-in or database queries.

To apply the starter database:
1. Open Supabase → SQL Editor.
2. Review `supabase/schema.sql`.
3. Run it in your development project.

**Security:** The starter SQL does not enable Row Level Security (RLS) or provide complete production policies. Do not store real personal data until RLS is enabled on every relevant table and role-specific policies are implemented, reviewed and tested. Never expose a Supabase service-role key in browser code or commit it to GitHub.

## 6. Project structure
```text
TutorSetu/
├── public/
│   ├── images/
│   └── icons/
├── src/
│   ├── app/
│   │   ├── about/
│   │   ├── become-a-tutor/
│   │   ├── contact/
│   │   ├── courses/
│   │   ├── dashboard/
│   │   │   ├── admin/
│   │   │   ├── institute/
│   │   │   ├── student/
│   │   │   └── teacher/
│   │   ├── find-tutors/
│   │   ├── institutes/
│   │   ├── login/
│   │   ├── privacy/
│   │   ├── register/
│   │   ├── terms/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   ├── data/
│   ├── lib/
│   └── types/
├── supabase/
│   ├── policies.sql
│   ├── schema.sql
│   └── seed.sql
├── .env.example
├── .gitignore
├── next.config.ts
├── package.json
├── postcss.config.mjs
├── tsconfig.json
└── README.md
```

## 7. Available routes
| Route | Purpose |
|---|---|
| `/` | Homepage |
| `/about` | About TutorSetu |
| `/find-tutors` | Tutor search preview |
| `/courses` | Courses directory preview |
| `/institutes` | Institute directory preview |
| `/become-a-tutor` | Teacher interest form preview |
| `/login` | Login preview |
| `/register` | Account type selection preview |
| `/contact` | Contact placeholder |
| `/privacy` | Privacy policy placeholder |
| `/terms` | Terms placeholder |
| `/dashboard/student` | Student/Parent dashboard preview |
| `/dashboard/teacher` | Teacher dashboard preview |
| `/dashboard/institute` | Institute dashboard preview |
| `/dashboard/admin` | Admin dashboard preview |

Dashboard routes are not protected by authentication or authorization yet. Do not treat them as operational private dashboards.

## 8. Upload to GitHub

### GitHub website method
1. Sign in at https://github.com/.
2. Create a repository named `TutorSetu`.
3. Keep it **Private** during development.
4. Extract the ZIP on your computer.
5. Open the repository and select **Add file → Upload files**.
6. Upload the contents inside the extracted `TutorSetu` folder (not the ZIP file).
7. Commit to the `main` branch.

Make sure `.env.local`, `node_modules/` and `.next/` are not uploaded.

### Git command line method
Run these commands inside the project folder:
```bash
git init
git add .
git status
git commit -m "Initial TutorSetu project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/TutorSetu.git
git push -u origin main
```
Replace `YOUR_USERNAME` with your GitHub username. If a remote already exists, check it using `git remote -v` instead of adding a duplicate.

## 9. Deploy using Vercel
1. Visit https://vercel.com/ and sign in with GitHub.
2. Choose **Add New → Project**.
3. Import the `TutorSetu` repository.
4. Confirm Next.js is detected as the framework.
5. Add Supabase environment variables in Vercel Project Settings if configured.
6. Deploy and test the resulting URL.

Vercel can deploy updates automatically when changes are pushed to the connected GitHub branch.

## 10. Development roadmap
1. **Foundation:** finalize logo, colors, page design and mobile layout.
2. **Authentication:** secure signup/login, roles, email verification and account recovery.
3. **Marketplace:** teacher profiles, qualifications, subject/class/location filters, institute profiles and tuition requests.
4. **Dashboards:** parent/student, teacher, institute and admin workflows.
5. **Trust and privacy:** document access controls, verification states, report/block tools, parent-controlled child accounts, reviewed privacy policy and terms.
6. **Testing and launch:** responsive testing, access-control tests, database-policy tests, backups and a small city pilot.

## 11. Security checklist before real registrations
- [ ] Enable and test RLS on every database table.
- [ ] Add server-side role and ownership checks.
- [ ] Keep service-role keys and secrets server-side.
- [ ] Restrict private document storage.
- [ ] Do not publicly expose exact home addresses or children's private contact details.
- [ ] Keep child accounts and communications parent-controlled.
- [ ] Add moderation, report and block workflows.
- [ ] Publish legally reviewed privacy policy and terms.
- [ ] Establish data retention and deletion procedures.
- [ ] Test access using separate parent, teacher, institute and admin accounts.

## 12. Troubleshooting

**`npm` is not recognized:** Install Node.js LTS, reopen the terminal, then run `node -v` and `npm -v`.

**Port 3000 is busy:**
```bash
npm run dev -- -p 3001
```
Then open http://localhost:3001.

**Changes do not appear:** Stop the server with `Ctrl + C` and run `npm run dev` again. If needed, run `npm install`.

**Vercel build fails:** Review deployment logs, confirm the latest code is pushed, check environment variables and run `npm run build` locally.

**Supabase does not connect:** Verify the URL and public client key in `.env.local`, then restart the dev server. Never paste private keys into public issue trackers or chats.

## 13. Important limitations
- Forms do not save submitted information.
- Login and registration screens do not authenticate users.
- Tutor and institute directories do not load live database records.
- Dashboard pages are visual previews and are not access-controlled.
- Privacy and Terms pages are placeholders requiring legal review.
- SQL is an initial outline and needs additional tables, relationships, indexes, validation and tested RLS policies.

## 14. Project identity
- **Name:** TutorSetu
- **Tagline:** घर की पढ़ाई, मज़बूत नींव।
- **Category:** Education Technology / Education Marketplace
- **Initial market:** One city pilot
- **Expansion:** Across India
- **Primary users:** Parents, students, teachers, tutors and institutes

---
Made for the TutorSetu project.
