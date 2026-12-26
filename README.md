# Good Testimony International School – Cambridge Results Management

A responsive React/Vite web application scaffold with Supabase authentication and PostgreSQL storage.

## Included
- Years 1–11 (Years 1–6, 7–9 and 10–11)
- Learner registration
- Subject score entry (0–100)
- Editable grade boundaries and descriptors
- Individual printable A4 learner report
- Class ranking and class report
- Subject average graph
- Supabase online database integration

## Setup online database
1. Create a project at https://supabase.com.
2. Open the project's SQL Editor and run `supabase/schema.sql`.
3. In Supabase Authentication settings, enable Email sign-in. For a private school deployment, disable public signups after creating authorised staff accounts.
4. Copy the Project URL and anon/public key from Project Settings → API.
5. Copy `.env.example` to `.env` and fill in:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
6. Install and run:
   ```bash
   npm install
   npm run dev
   ```
7. Build with `npm run build`. Deploy the generated `dist` folder to Vercel, Netlify or another static host. Add the same environment variables to the host.

## Important production checklist
- The SQL policies are a starter policy allowing authenticated staff to manage all school records. Add staff roles and class-level access policies before using with live learner data.
- Restrict account creation to authorised staff; do not publish an open registration link.
- Configure database backups and recovery in Supabase.
- Confirm the school's approved grading policy before issuing official reports. The included grade bands are editable examples, not an official Cambridge scale.
- The subject catalogue is a configurable starter list. Review it against the exact subjects offered by each year group and Cambridge syllabus.
- Upload the school's approved logo and the authorised Cambridge International logo asset before production branding. The crest in this starter is a text placeholder, not an official logo.

## Notes
Preview mode shows sample data and does not save it to a shared database. Online multi-user storage becomes active after Supabase is configured.
