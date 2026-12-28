# Generals Δ privacy on Android

This notice covers the Android app and the built-in online service operated by Xlucu. You can play offline without an account.

## On your phone

Use Android’s file picker to select game folders, maps or a photo. The app prepares game files locally and stores settings, saves and replays on your phone. Replays can include player names and actions. Local diagnostics can include your device model, Android and app versions, memory use and recent app exits. Review reports before sharing them.

The app keeps up to 48 recent connection recovery events in local app storage. Each entry contains a timestamp, event number, elapsed time and a numeric reason or connection close code. This log does not include player names, room codes, sign-in credentials, messages or audio. New events replace older entries.

## Online play

**Multiplayer → Online** connects to the lobby hosted on Cloudflare. The app sends its version, your player name and a random installation ID to prevent duplicate guest listings. Players can see your name, lobby status, public room details and, if signed in, your friend code.

The service checks room passwords, pairs players, measures connection quality and buffers recent commands in memory to keep matches synchronized. It normally reserves a disconnected player’s seat for 45 seconds. In direct games, the service can retain the host’s room reservation for up to three extra minutes while a guest plays. The reconnect window in synchronized matches is still limited to 45 seconds from the last confirmed progress.

Direct WebRTC connections can reveal your IP address to other participants. Cloudflare’s connection and relay services may also process it. Optional third-party networking apps have their own privacy practices.

## Profiles and rankings

- **Device accounts.** Your private sign-in key stays on your phone. The service stores your public key, player name, friend code, friend requests, friends and blocks. Friends can see when you are online.
- **Google.** If you choose Google sign-in or linking, the service verifies a Google ID token and keeps a hashed Google account identifier for future sign-ins. It does not save the token or your Google email address.
- **Avatars.** Saving a photo uploads a cropped 96 × 96 JPEG. The service stores your avatar. Other signed-in players can view it and your ranked statistics.
- **Ranked matches.** Your profile shows the latest 20 results. The service also keeps ratings and separate records of match IDs, player IDs, results and times to prevent double scoring. Account and match records have no automatic deletion date.

## Chat and voice

Lobby chat is public. The service can read lobby and room chat, invitations and friend-only messages during delivery. It keeps no server chat history. Blocking an account cannot filter guests or hide ordinary room chat.

Voice chat requires microphone permission. **My team** reaches teammates on that channel. **Everyone** includes opponents who select it. Audio travels directly or through an encrypted relay. The app and room service do not record voice calls. Tap the microphone to mute or revoke permission in Android settings.

## Your data

Clearing app data or uninstalling can lock you out of an unlinked profile. It does not delete server records. There is no in-app account deletion button.

For access, correction or deletion requests, email [xlucugamer@gmail.com](mailto:xlucugamer@gmail.com) with your friend code and request. Never send passwords, sign-in codes or private keys.
