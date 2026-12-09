# 3 Vallées Guide (offline)

The trip guide for the mountain: valley sketch, "Which way today?", sector routes,
terrain tick-list, emergency numbers and home address. It's saved on each phone,
so it opens with no signal.

Training and logging stay in the Ski Ready app on Claude.

## Files
- index.html: the guide
- sw.js: saves the guide on the phone for offline use
- manifest.webmanifest, icon-*.png: home-screen name and icon

## Put it online (once, about 10 minutes, easiest on a computer)
1. Sign in at github.com (create a free account if needed).
2. Top right "+" > New repository. Name: 3v-guide. Choose Public. Create repository.
3. Click "uploading an existing file". Unzip first, then drag in all the files (not the folder or the zip). Click "Commit changes".
4. Settings > Pages. Under "Build and deployment": Source = Deploy from a branch, Branch = main, folder = / (root). Save.
5. Wait 1 to 2 minutes, then refresh that page. It shows your link:
   https://YOUR-USERNAME.github.io/3v-guide/

Public means anyone with the link can open it. It holds only public numbers and the
residence name, with no apartment number, dates or booking details.

## On each phone (with signal)
- iPhone: open the link in Safari > Share > Add to Home Screen.
- Android: open the link in Chrome > menu > Add to Home screen (or Install app).
- Open it once from the new icon. The line under the countdown should say
  "Saved for offline use ✓".
- Test: turn on airplane mode and open the icon. It should say "working offline ✓".

## Updating it later
Upload the new files over the old ones (same names), and change VERSION at the top
of sw.js (for example v1 to v2). Phones pick up the update the next time the guide
is opened with signal; open it twice if the change doesn't appear.

## Notes
- Links to weather, the live lift map, PDFs and Google Maps need signal.
  Save the PDF trail maps to each phone before the trip.
- "Skied it" ticks are saved on that phone only. The group list is in Ski Ready.
