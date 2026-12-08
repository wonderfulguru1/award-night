# ECEWS Abuja End of the Year Award

The ECEWS Abuja End of the Year Award site. Data is stored in Firebase (Firestore) and the site is hosted on Vercel.

- `/` — the landing page: vote for one staff member in each of the 19 award categories (email required first; votes are final)
- `/nominate` — the nomination page (hidden: not linked from the landing page)
- `/suggest` — the category suggestion page with the word map (hidden)
- `/admin` — the admin page (Google sign-in, admins only): live results, votes CSV, nominations, suggestions

Staff who can be voted for are in the `STAFF` list in `index.html`.

## Changing the award categories

The categories live in `index.html`, in the `AWARDS` list near the top of the script. Each one has an `id` (keep it unchanged once nominations start), a `name` and a `desc`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website |
| `firestore.rules` | Security rules: who can read and write what |
| `vercel.json` | Makes `/admin` work on Vercel |

## 1. Set up Firebase (one time)

Open the [Firebase console](https://console.firebase.google.com/) and select the project **intouch-dev-269817-de0b4**.

1. **Create the database.** Build → Firestore Database → Create database (choose a location close to Nigeria, e.g. `europe-west`). Start in production mode.
2. **Publish the security rules.** Firestore Database → Rules → replace everything with the contents of `firestore.rules` → Publish.
3. **Turn on sign-in methods.** Build → Authentication → Get started → Sign-in method:
   - Enable **Anonymous** (lets visitors suggest without creating an account).
   - Enable **Google** (for admins).
4. **Add yourself as an admin.** Firestore Database → Data → Start collection:
   - Collection ID: `admins`
   - Document ID: your Google email in **lowercase**, e.g. `jane.doe@gmail.com`
   - Add any field, e.g. `role` = `admin` → Save.
   Repeat for each admin.

## 2. Deploy to Vercel

**Option A — Vercel CLI (quickest)**
1. Install the Vercel CLI: `npm i -g vercel`
2. In this folder run: `vercel` and follow the prompts, then `vercel --prod`.

**Option B — via GitHub**
1. Put these files in a GitHub repository.
2. In [Vercel](https://vercel.com/new), import the repository. Framework preset: **Other**. No build command, output directory is the root. Deploy.

## 3. Allow your Vercel domain in Firebase

Authentication → Settings → **Authorized domains** → Add domain → add your Vercel address, e.g. `ecews-awards.vercel.app` (and any custom domain). Without this, admin sign-in won't work.

## 4. Check it

1. Open your site, switch to **Suggest a category**, and add a test suggestion. It should appear on the word map.
2. Open `https://your-site.vercel.app/admin`, sign in with Google, and confirm you see the Admin page and your test suggestion.

## Good to know

- **The Firebase keys in `index.html` are meant to be public.** Firebase web config isn't a secret; the security rules are what protect the data. For extra safety, restrict the API key to your domains in Google Cloud Console → APIs & Services → Credentials.
- **Visitors are anonymous.** Each browser gets its own anonymous ID, so the admin page shows suggesters as "Guest …1234". That's fine for suggestions; when voting is switched on later, consider requiring Google sign-in so people can't vote again from another browser.
- **After changing `firestore.rules`, publish it again** in Firebase → Firestore Database → Rules, or the change won't take effect.
- **Bringing back the other sections later:** in `index.html`, find `const ON=new Set(['suggest','admin']);` and add `'dashboard'`, `'nominate'`, `'vote'` or `'audit'`.
