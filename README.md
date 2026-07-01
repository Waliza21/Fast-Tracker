# Qada Tracker — installable version

This folder is a tiny, self-contained website. Host it for free and add it to
your phone's home screen to use it like a real app.

## Fastest path: GitHub Pages

1. Create a new GitHub repo (e.g. `qada-tracker`), public.
2. Upload all 5 files in this folder: `index.html`, `manifest.json`, `sw.js`,
   `icon-192.png`, `icon-512.png` — keep them in the repo root, no subfolder.
3. In the repo: Settings → Pages → Source → set to the `main` branch, root
   folder. Save.
4. Wait a minute, then your tracker is live at:
   `https://<your-username>.github.io/qada-tracker/`

## Add it to your home screen

- **Android (Chrome):** open the link above, tap the ⋮ menu → "Add to Home
  screen" (or Chrome may prompt automatically). It installs like an app —
  own icon, opens full-screen, no browser bar.
- **iPhone (Safari):** open the link, tap the Share icon → "Add to Home
  Screen".

Once added, it behaves like any other app on your phone. Your data is saved
in the browser on that device (`localStorage`), so it stays put between
opens — it just isn't synced to other devices unless you build the Flutter
version with real cloud storage later.

## Notes

- This version is separate from the one in your Claude conversation — the
  Claude one uses Claude's own storage and only works inside claude.ai;
  this one uses the browser's storage and works anywhere once hosted.
- If you ever swap this for the real Flutter app, the data model here
  (`year → total fasts owed → list of completion dates`) is exactly what
  you'd recreate with Supabase — nothing here goes to waste.
