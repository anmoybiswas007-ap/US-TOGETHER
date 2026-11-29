# US TOGETHER — prototype

This is a front-end prototype, not a functioning two-user service yet.

## What works
- Responsive dashboard UI
- Generate a sample pairing code
- Copy the sample code
- Validate a partner-code format

## What does not work yet
- Pairing across two phones
- Online/offline and last-seen sync
- App usage monitoring
- Live camera streaming

Those features need a secure backend, user authentication, explicit consent flows, and platform-specific implementation. iOS does not allow arbitrary monitoring of other apps. Camera sharing must be actively approved by the person whose camera is used.

## Add to iPhone Home Screen
A PWA must be served from an HTTPS website:
1. Upload these files to a static host that provides HTTPS (for example, GitHub Pages).
2. Open the published HTTPS address in Safari on iPhone.
3. Tap Share → Add to Home Screen → Add.

Opening index.html as a local file is not enough for reliable PWA installation.
