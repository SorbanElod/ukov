# Placeholder site — udvarhelyszekicserkeszekert.ro

Static placeholder for the scout association's `.ro` domain, hosted on Firebase
Hosting. Purpose: prove to Google for Nonprofits (Goodstack review) that the
domain is officially associated with the organization, alongside the DNS TXT
verification record.

## One-time setup (new Firebase account)

```bash
cd /Users/elod.sorban/repos/ukov
npm install
npx firebase login            # opens browser — sign in with the NEW Google account
```

Create the Firebase project in the console:
https://console.firebase.google.com → Add project → e.g. `ukov-placeholder`
(remember the project ID), enable **Hosting** in it, then either:

```bash
npx firebase use --add        # pick the project interactively
# or edit .firebaserc and set "default" to your project ID
```

## Deploy

```bash
npx firebase deploy --only hosting
```

Site will be live at `https://<project-id>.web.app`.

## Connect the custom domain

1. Firebase console → Hosting → **Add custom domain** →
   `udvarhelyszekicserkeszekert.ro` (and `www.udvarhelyszekicserkeszekert.ro`).
2. Firebase shows a **TXT record** (ownership verification) and **A records**.
   Add all of them in the **Cloudflare DNS panel** for the domain
   (zone must already be on Cloudflare; keep these records **grey-cloud /
   DNS-only** to avoid any verification issues).
3. Wait for Firebase to show the domain as "Connected" (a few minutes), SSL
   certificate is issued automatically.

## Google for Nonprofits verification (do BOTH)

- In Cloudflare DNS: `TXT` at apex `@` =
  `google-site-verification=...` (from Google Workspace setup). Keep it forever.
- Optionally also uncomment the `<meta name="google-site-verification">` tag in
  `public/index.html`, then redeploy.

## Before the Google review

Add the CIF and a contact email on this domain to `public/index.html`
(see the TODO comment there), then redeploy. The legal name on the page must
match the Ministry of Justice / ANAF registry exactly:
`Asociatia Cercetasii Zonei Odorhei - Udvarhelyszeki Cserkeszekert (c.z.o. - U.sz.cs.)`

## Local preview

```bash
npm run serve                 # http://localhost:5000 (no login needed, demo project)
```
