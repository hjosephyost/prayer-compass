Prayer compass: stand-alone version

These five files are the whole app:
  index.html, sw.js, manifest.webmanifest, icon-180.png, icon-512.png
None of them contain your family's names or places. Those are in
prayer-compass-backup.json, which you keep private and import on the phone.

Put it online for free with GitHub Pages (about 10 minutes, once)
1. Sign in at github.com (create a free account if needed).
2. Click + (top right) > New repository. Name it prayer-compass. Public. Create.
3. On the new repository page click "uploading an existing file",
   drag in the five files above (not the backup file), click Commit changes.
4. Settings > Pages. Under "Branch" pick main and / (root), click Save.
5. After a minute the page shows your address, like
   https://YOURNAME.github.io/prayer-compass/

Put it on the iPhone
1. Open that address in Safari.
2. Share button > Add to Home Screen.
3. Open it from the home screen, tap Import backup, choose
   prayer-compass-backup.json (save it to the Files app first), or paste its text.

Updating to a new version (on the laptop)
- In the prayer-compass repository: Add file > Upload files, drag in the new
  files, Commit changes. Then open the app on the phone with a signal; the
  version number at the bottom of the screen shows which one you have.
  Your list stays on the phone through updates.

Using it
- New users start with a Welcome screen and add their own people and places.
- Edit list: reorder with the arrows, Edit a person, + Add a person or place.
- Standing at > Use my location uses the phone's GPS. It works with no cell
  signal; give it up to 30 seconds outdoors.
- Place search (for trips and new places) needs a signal.
- After changes, tap Backup > Save backup file now and then.
- Live arrow: tap it and allow motion. If it disagrees with the iPhone Compass
  app (with Use True North on), nudge "Arrow correction" until they match.
