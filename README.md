# Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/da7479ba-4e29-4df2-848e-77eff3d1e427

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/da7479ba-4e29-4df2-848e-77eff3d1e427) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/da7479ba-4e29-4df2-848e-77eff3d1e427) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?
## Environment setup (Supabase)

1. Create `.env.local` in the project root:

```
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=YOUR_ANON_PUBLIC_KEY
```

2. Restart dev server after changes:

```
npm run dev
```

3. In Supabase → Authentication → URL Configuration, add your local dev URL to Redirect URLs (e.g., `http://localhost:5173`).

## Database migrations

- The `supabase/migrations` folder contains schema and policy files. Apply them in Supabase SQL Editor (or via the CLI) in order.
- Optional: the `20251005120000_indexes_policies.sql` adds useful indexes and basic insert/update RLS policies for authenticated users.


Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)
