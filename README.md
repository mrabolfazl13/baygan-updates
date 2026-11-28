# Baygan update manifests

This public repository contains only **signed, public update manifests** for
the Baygan Android app. It contains no application source, user data, documents,
keys, or signing material.

- Fixed endpoint:
  `https://raw.githubusercontent.com/mrabolfazl13/baygan-updates/main/baygan/android/stable.json`
- Manifest format: signed JSON with an RSA/SHA-256 `manifest_signature`.
- The manifest points only to the official Cafe Bazaar listing:
  `https://cafebazaar.ir/app/ir.sandiyar.vault`
- The app never downloads or installs an APK. Bazaar performs installation.

The public key embedded in the app is:
`app/src/main/res/raw/update_public_key.pem`.

Do not commit private keys here. The manifest is signed in the private Baygan
build repository and copied here after verification.
