# Box Inventory — Setup Guide (plain English)

Your app is live in this repository. Follow these steps in order. Total time: about 15 minutes.

---

## Step 1 — Turn on GitHub Pages (this puts your app on the internet)

1. Open https://github.com/SMK070205/box-inventory
2. Click **Settings** (top tabs).
3. In the left sidebar click **Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Set **Branch** to **main** and folder **/ (root)**, then click **Save**.
6. Wait 1–2 minutes, then refresh. Your site will appear at:

   **https://smk070205.github.io/box-inventory/**

7. Open that address on your phone, then in Safari/Chrome choose **Add to Home Screen** so it behaves like a real app.

---

## Step 2 — Create the free cloud database (Supabase)

Skip this to use the app on one device only. Do it to sync boxes and photos across all your devices.

1. Go to https://supabase.com and click **Start your project** (free — sign in with GitHub or email).
2. Click **New project**. Name it anything (e.g. `boxes`), pick a database password (write it down), choose the region closest to you, click **Create**. Wait ~2 minutes.
3. In the left sidebar click the **SQL Editor** icon, click **New query**, paste the block below, and click **Run**:

```sql
create table if not exists public.boxes (
  box_number text primary key,
  contents text not null default '',
  photos jsonb not null default '[]',
  updated_at timestamptz not null default now()
);
alter table public.boxes enable row level security;
drop policy if exists "anon full access" on public.boxes;
create policy "anon full access" on public.boxes
  for all using (true) with check (true);
```

4. In the left sidebar click **Project Settings** (gear) → **API**.
5. Copy two values:
   - **Project URL** — looks like `https://abcd1234.supabase.co`
   - **anon public key** — the long `eyJhbGci…` string under *Project API keys* (the anon/public one, NOT the service_role secret).

---

## Step 3 — Connect the app to your database

1. Open your app (the GitHub Pages address) on any device.
2. Tap the **Settings** tab.
3. Paste the **Project URL** and the **anon key**, tap **Save & Connect**.
4. You should see “✅ Connected to cloud database.” Done — every device you do this on now shares the same data.

---

## Step 4 — Daily use

**Create a box:** Boxes tab → **+ New Box** → it suggests the next number → type the contents, add photos → **Save Box**. The QR code appears on the box's page.

**Print a label:** Open the box → **🖨 Print QR Label** → print (or screenshot the QR and print the photo). Stick it on the bin.

**Find a box later:** Scan tab → point camera at the sticker → the box's contents and photos appear instantly. You can also search or type the number manually.

**Re-label a box:** Open it → **✏️ Edit** → change the contents → Save. The sticker never changes; the data does.

---

## Good to know

- **Photos** are compressed to about 100 KB each before saving, so the free Supabase tier (500 MB) holds several thousand photos.
- **Anyone with your site's address** can view boxes and scan codes (fine for home/family use; access control can be added later).
- **Local mode** (before Step 2) keeps data only in that one browser — clear it and it's gone. Turn on Supabase before entering lots of data.
- **Update the app:** ask me to change something and I'll push new files to this repo; the live site updates automatically in a minute or two.
