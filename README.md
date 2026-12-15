# AlienX Display + Control Center

- Control center: https://alien-servant.github.io/alien-virtual-display/
- iPhone / installable web display: https://alien-servant.github.io/alien-virtual-display/display.html
- Android APK source: https://github.com/alien-servant/virtual-display-phone

The new `display.html` is an installable PWA view with a transparent 1200 × 1200 canvas, portrait full-screen layout, ntfy relay receiver, and optional Screen Wake Lock request. Its iPhone 8 design target is 375 × 667 CSS pixels; modern iPhones scale to their available viewport.

## Install on iPhone
Open the display URL in Safari, tap Share, choose Add to Home Screen, then launch AlienX Display and enter the same private channel as the control center.

## iOS limitations
A website cannot draw an overlay on top of other iPhone apps or capture/replace the iPhone's system display. iOS suspends ordinary web pages and PWAs when backgrounded; service workers cannot keep a persistent network listener alive. Screen Wake Lock is best-effort and can be released by iOS. The display receives commands while open and reconnects when brought back to the foreground. This does not replace the Android overlay APK's behavior.

The ntfy channel is a public relay topic, not authentication. Use a long, random, private channel name; do not use a short guessable code for a public deployment.
