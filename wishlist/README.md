# Wishlist — Demo 0.1

A mobile-first Vietnamese wishlist and mood-calendar prototype.

## Run
Open `index.html` in a browser or deploy the repository with GitHub Pages. The demo is dependency-free.

## Included
- Pastel background palette
- Three lists: Today's shopping, My wishes, Completed
- Monthly calendar and daily mood markers
- Local browser persistence via localStorage
- Demo login screen and share placeholder

## Demo limitations
Authentication is simulated. Data stays in the current browser/device. Cross-device sync, QR sign-in, Facebook/Google OAuth, and a real shared community require a backend, user accounts, secure session handling, and a database. These are intentionally not represented as working features in this prototype.

## Next development phase
1. Add backend (Firebase Auth + Firestore or Supabase Auth + database).
2. Implement phone/email and social authentication.
3. Add QR device pairing with expiring, single-use tokens.
4. Sync shared lists and moods across authorized devices.
5. Add PWA manifest, service worker, and install flow.
6. Build privacy controls for community sharing.
