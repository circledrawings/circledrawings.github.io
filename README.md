# circledrawings.github.io

Holds `.well-known/assetlinks.json`, which proves the Yard Sale Helper Android app
(`io.github.circledrawings.yardsalehelper`) and the website belong together, so the app opens
full-screen and Google Play payments work. Android only looks for this file at the top of
the domain, which is why it lives here and not in the yard-sale-helper repo.
The fingerprint is Play Console's "App signing key" SHA-256 (public, not a secret).
