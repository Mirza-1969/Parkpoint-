ParkPoint - find my parked car (draft)

WHAT YOU NEED
Real GPS only works when the app is opened over https (or on localhost).
Opening index.html straight from a file will not give GPS; it falls back to Demo mode.

EASIEST WAYS TO HOST (free, no coding)
1. Netlify Drop: go to app.netlify.com/drop and drag this whole ParkPoint folder in. You get an https link.
2. GitHub Pages: upload the files to a new repository, then Settings > Pages.
3. Any web hosting that serves these files over https.

INSTALL ON THE PHONE
- Android (Chrome): open the https link, menu > Install app / Add to Home screen.
- iPhone (Safari): open the https link, Share > Add to Home Screen.
Allow Location when asked. On iPhone also tap 'Enable compass' once inside the app.

NOTES
- Spots, notes and photos are stored only on that phone's browser. Nothing is uploaded.
- After the first load the app opens offline (maps links and address lookup still need internet).
- You save the spot yourself when you leave the car; automatic detection needs a native app.
- Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png.
