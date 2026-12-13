# Virtual Display Control Room

This is the GitHub-hosted web control panel for the companion Android APK.

- **Control Room:** https://alien-servant.github.io/alien-virtual-display/
- **Android APK source and build:** https://github.com/alien-servant/virtual-display-phone

Enter the same private channel code in the Android app and this page. The web app sends pixel commands to the Android overlay through ntfy.sh. The APK draws on a transparent, touch-through 1200 × 1200 layer; untouched pixels remain transparent so the phone display underneath is visible.

## Controls

Use the visual controls to set RGB color, fill all pixels, draw rows/columns, tap individual preview pixels, clear the layer, or stop the overlay. The `=` command language is also supported.

- `=01x1` — clear to transparent
- `=p10xall=16711680` — fill red
- `=p10xrow12=255` — set row 12 blue
- `=p10xcol8=65280` — set column 8 green
- `=p10xp1441=16777215` — set linear pixel 1441 white
- `STOP` — stop and remove the overlay service

## Security and Android limitations

The demo relay is public and unauthenticated. Treat the channel code as a secret; anyone who knows it can draw on or stop the overlay. Use a long random code and do not publish it.

The APK intentionally creates no notification. A partial CPU wake lock helps polling continue with the screen off, but it does not keep the screen lit or prevent Android from killing a background service. Reopen the APK and start it again if Android stops it. See the APK repository README for details.
