# Voting Page Setup Guide

Total setup time: ~10 minutes, zero cost.

## Step 1: Create a Supabase Project (free)

1. Go to [supabase.com](https://supabase.com) and sign up (GitHub login works)
2. Click **New Project**
3. Name it anything (e.g., `ai4transrights-vote`)
4. Set a database password (save it somewhere)
5. Choose the region closest to your audience
6. Click **Create new project** and wait ~2 minutes for it to spin up

## Step 2: Create the Votes Table

1. In your Supabase dashboard, go to **SQL Editor** (left sidebar)
2. Click **New Query** and paste this:

```sql
-- Create the votes table
CREATE TABLE votes (
  id uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  created_at timestamptz DEFAULT now(),
  legal_shield int DEFAULT 0,
  safety_platform int DEFAULT 0,
  first_person_stories int DEFAULT 0,
  counter_narrative int DEFAULT 0,
  coalition_mapping int DEFAULT 0,
  economic_impact int DEFAULT 0,
  counter_swarm int DEFAULT 0,
  identity_vaults int DEFAULT 0,
  empathy_machine int DEFAULT 0,
  the_mirror int DEFAULT 0
);

-- Enable Row Level Security
ALTER TABLE votes ENABLE ROW LEVEL SECURITY;

-- Allow anyone to submit a vote (insert)
CREATE POLICY "Allow anonymous inserts"
  ON votes FOR INSERT
  TO anon
  WITH CHECK (true);

-- Allow anyone to read votes (for results)
CREATE POLICY "Allow anonymous reads"
  ON votes FOR SELECT
  TO anon
  USING (true);
```

3. Click **Run** — you should see "Success"

## Step 3: Get Your API Credentials

1. Go to **Settings** > **API** (left sidebar)
2. Copy your **Project URL** — looks like `https://abcdefg.supabase.co`
3. Copy your **Publishable key** — starts with `sb_publishable_` (found under "Project API keys")

> **Note:** Supabase has moved from legacy `anon` JWT keys to new publishable keys. If your project still shows the legacy `anon` key, that will work too — but new projects use the publishable key format. See [Supabase discussion #29260](https://github.com/orgs/supabase/discussions/29260) for details.

## Step 4: Update the Voting Page

Open `index.html` and find these lines near the top of the `<script>` section:

```javascript
const SUPABASE_URL = 'YOUR_SUPABASE_URL';
const SUPABASE_KEY = 'YOUR_SUPABASE_PUBLISHABLE_KEY';
```

Replace with your actual values:

```javascript
const SUPABASE_URL = 'https://abcdefg.supabase.co';
const SUPABASE_KEY = 'sb_publishable_...your-key-here';
```

## Step 5: Deploy to GitHub Pages (free)

1. Create a new GitHub repository (e.g., `ai4transrights-vote`)

2. Push the `docs/community-vote/` files:
   ```bash
   cd /path/to/savethetrans
   git init
   git add docs/community-vote/
   git commit -m "Add community voting page"
   git remote add origin git@github.com:YOUR_USERNAME/ai4transrights-vote.git
   git push -u origin main
   ```

3. Go to the repo on GitHub > **Settings** > **Pages**
4. Under "Source", select **Deploy from a branch**
5. Select `main` branch and `/docs` folder
6. Click **Save**

Your site will be live at: `https://YOUR_USERNAME.github.io/ai4transrights-vote/community-vote/`

## Step 6: Test It

1. Open the URL in your browser
2. Distribute 5 votes across the ideas
3. Click Submit
4. Verify results appear
5. Check your Supabase dashboard > **Table Editor** > `votes` to confirm the row was created

## Security Notes

- The **publishable key** is safe to expose in frontend code — it only allows the operations permitted by Row Level Security policies
- The policies above only allow INSERT and SELECT — nobody can update or delete votes
- No personal data is collected — only vote counts per idea
- localStorage prevents the same browser from voting twice (honor system, not bulletproof — and that's fine for community temperature-checking)

## Optional: Custom Domain

If you have a domain, you can configure it in GitHub Pages settings for a cleaner URL.
