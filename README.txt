VGE PAYMENT HUB - ANDROID APP
=============================

This folder is an installable web app. Once installed it has its own icon, opens full screen
and works with no internet. Your records are saved on the phone, never in these files.

1) PUT THE FOLDER ON A WEBSITE (one time, free)
   Installing needs the files to come from a secure web address (https).
   Upload this whole folder to any free static host, for example Netlify Drop,
   Cloudflare Pages or GitHub Pages. You will get an address like https://your-name.example.app
   The site only holds the empty app. No student or payment data is in it.

2) INSTALL ON ANDROID
   Open that address in Chrome on the phone, tap the three-dot menu, then
   "Install app" (or "Add to Home screen"). Open it from the new icon.

3) BRING YOUR DATA ACROSS
   On the online dashboard: Sync tab > Export data file. Send the file to the phone
   (WhatsApp, email, Drive). In the app: Sync tab > Bring data in > choose the file > Apply changes.
   To send phone changes back: Export data file in the app, then Bring data in on the online dashboard.
   Do this in both directions to keep both copies the same.

CLIENT VIEW (hide payments)
   Tap "Client view", tick the payment types to hide (University is ticked to begin with),
   optionally set a 4 to 6 digit PIN, then Start client view.
   Hidden payments disappear from totals, charts, tables, student details and the payments list.
   The app becomes read-only and the Sync tab is hidden so nothing can be exported.
   Exit client view (with the PIN if you set one) to see everything again.
   The PIN stops casual tapping. It is not strong security: someone who can clear the app's
   data can get past it, and that also deletes your saved records.

BACKUP
   Records live in the phone's browser storage for this app. Clearing the browser or app data
   deletes them. Use Sync > Export data file now and then as a backup.

OPTIONAL: ANDROID APK
   Once the site is live, a service such as pwabuilder.com can wrap it as an Android package.
   That step is outside this folder and has not been tested here.
