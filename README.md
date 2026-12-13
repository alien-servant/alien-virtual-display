# alienX display control center

The GitHub-hosted web control panel for the **alienX display** Android APK.

- **Control center:** https://alien-servant.github.io/alien-virtual-display/
- **Android APK source and build:** https://github.com/alien-servant/virtual-display-phone

Enter the same private channel code in the Android APK and this web app. The web app sends pixel commands through ntfy.sh. The APK draws on a transparent, touch-through 1200 × 1200 layer; untouched pixels remain transparent so the phone display underneath stays visible.

Use the visual controls for RGB color, fill, rows, columns, individual pixels, clear, and remote STOP. The `=` pixel command language is also supported.

The demo relay is public and unauthenticated. Keep the channel code private and use a long random code. The APK uses a partial CPU wake lock but no foreground-service notification; Android may stop the service in the background.
