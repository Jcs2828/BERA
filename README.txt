BERA - Android install package
==========================================

This is an installable web app (PWA). It works offline after the first load,
has its own home-screen icon, and opens full screen like a normal app.

STEP 1 - Put the folder online (free, one time)
  Easiest: go to app.netlify.com/drop and drag this whole folder onto the page.
  Sign in so the site is kept (anonymous drops can expire).
  Alternative: upload the files to a GitHub repo and turn on GitHub Pages.
  Any static host over HTTPS works.

STEP 2 - Install on your Android phone
  Open the site address in Chrome. Tap the menu (three dots) and choose
  "Install app" or "Add to Home screen". Open it from the new icon.

STEP 3 (optional) - Real APK file
  Go to pwabuilder.com, enter your site address, and choose the Android
  package. The manifest (manifest.json) and service worker (sw.js) in this
  folder are what it checks for. It produces an APK/AAB you can install. This needs your own
  signing step and I have not tested it.

MOVING YOUR DATA
  Your ticks, log and edits live in the browser you used. Open the old page,
  go to the Log tab, tap "Copy backup". In the installed app, open the Log tab,
  tap "Restore backup" and paste.

UPDATING
  Upload new files to the same site. If the old version still shows, open the
  site once while online, then reopen the app.
