# Android release history

## 1.2.2 · Command hotkeys and input fixes

[Release notes](RELEASE-NOTES.md) · [العربية](RELEASE-NOTES.md#العربية) · [Hotkey guide](HOTKEYS.md)

- Preview four command presets by army and unit, or save a custom copy of each. The previous German preset remains the default.
- Use the PC panel with a mouse and keyboard, keep the microphone available and turn touch buttons back on when needed.
- Prevent a mouse click from ordering the same unit twice through the touch input path. Recover from interrupted selections and keep construction controls at their usual size.
- On Android 10 or later, the game requests priority for side drags while playing or watching. System and device limits still apply.

## 1.2.1 · Smaller Android download

[Release on GitHub](https://github.com/xlucu/Generals-Delta/releases/tag/v1.2.1-android.1)

- The signed APK is now 119.4 MB, down from 229.1 MB. It keeps both offline guides in all 15 languages. The guides and fonts share repeated data, and the animated background uses lossless WebP.
- Download **Generals.apk** and install it over your existing public app. The Android package and signing certificate are unchanged.
- The 1.2.0 game engine and combat rules are unchanged.

## 1.2.0 · The Command Update

[Release on GitHub](https://github.com/xlucu/Generals-Delta/releases/tag/v1.2.0-android.1) · [Detailed changes to units and buildings](PATCH-NOTES.md)

- Browse a redesigned lobby with room filters, a resizable player and chat area, and a separate portrait layout. The sign-in screen adds an animated valley scene and audio transitions.
- Online play requires a Google-linked profile. The lobby includes in-game support and reports. The Android guides explain how to restore a previously linked profile.
- Customize button positions, scale and opacity. Separate the number row and add saved groups to a selection. Use touch, mouse, keyboard or both peripherals. Touch hosts can restrict their room and players can review mixed-control pairings.
- Spectators can zoom out farther, inspect players and compare two armies. Defeated players join the observer channel with the microphone muted.
- Choose maps separately for casual and ranked Quick play. Approved maps and previews can update without an app release. Ranked recovery distinguishes a verified single disconnect from a double disconnect.
- Integrated 65 community gameplay changes. The first upgraded Helix bomb is immediately available. Each player can place up to five map signals. The game checks simulation compatibility before a match.

## 1.1.0 · Generals Δ for Android

The first Android release with a built-in online lobby. See [the 1.1.0 release notes](https://github.com/xlucu/Generals-Delta/releases/tag/v1.1.0-android.1) and [community contributions](CREDITS.md#generals-online).

- HQ General now appears as **Generals Δ** with a Humvee icon and matching transparent home screen widget.
- The skippable parachute intro now includes a voice and title card for “Generals Delta. Take command. Anywhere.” The original opening movie still comes from the player's game files.
- Tap your profile at the top of the lobby for friends and rankings. A gold dot opens Friends directly. Profiles show **0.1** until the first ranked result.
- Rendering pauses while Android opens a document picker and resumes once the game surface is ready again.
- Open **Multiplayer → Online** to play. Android settings retains the guide. Match setup now has a **Send** button above the keyboard.
- The lobby profile shows ratings and supports friend requests, blocking, friends-only messages and a choice of eight insignias or a custom photo. The Google account link has a visible label.
- Tap the microphone to choose **My team** or **Everyone**. A globe indicates the cross-team channel. Tap once to mute.
- Create or join a room to enter the map and army screen. Filter public rooms, invite friends, or play casual and ranked 1v1 Quick Match. Select at least 8 of 12 maps. Compare monthly and all-time Elo.
- The engine checks ARM64 simulation compatibility before a match. All phones should use the same release.
- The Vulkan renderer copies graphics and compute pipeline handles under lock and now saves the first entry in its state cache.
- A second interruption before the first game update can be retried. Rejoining a room no longer restores an expired match seat. Ten connection notices follow the selected language across 15 languages.
- The game can reserve a disconnected player's seat for up to 45 seconds from the last confirmed progress. Reconnecting phones try to catch up using recent orders. Recovery depends on the connection and the available command history.
- Compatible servers send public room changes as they happen. Older servers retain seven-second refreshes.
- Idle lobby connections close after 35 seconds in the background. Returning to the lobby reconnects automatically. The change does not apply to a player in match setup, matchmaking or a game.
- Lobby and room lists transfer fewer repeated entries. During games the server groups changes to displayed ping values, while seat and connection changes still arrive immediately.
- Hold a number for a quarter of a second to assign a group at the default speed. Tap the number to recall it.
- In team matches, **Withdraw** transfers units, buildings and money to the first surviving ally. **Surrender** removes the army without a transfer.
- The multiplayer guide covers the new controls and lobby in all 15 interface languages.

## 1.0.1-adaptive.1 · November 24, 2026

First public release under the HQ General name, maintained by Xlucu.

- **Touch and production.** Select units, drag from the command ring, draw movement routes, recall groups, drive a selected Humvee with the joystick and save per-building production presets. The custom editor and illustrated guides explain the gestures.
- **Display and engine.** The Android integration separates the 60 FPS render target from the 30 Hz simulation. Engine work includes reducing repeated shadow and lighting work, avoiding construction-caption allocations for objects that do not display them, and investigating frame stalls from path searches. Device speed depends on the workload.
- **Android multiplayer.** Direct Connect supports phone-to-phone play. The in-game Play online guide explains virtual network setup for players on separate networks.
- **Community changes.** Selected changes from TheSuperHackers' GeneralsGamePatch2 are adapted for Android during import. Credit for the original fixes belongs to their authors.
- **Installation and maps.** Choose the parent folder once to import supported files from your own PC installation. Add skirmish maps or map packs from Android storage. The startup movie is prepared from the supported original file on the phone.
- **Guides and language.** Read the simplified and advanced guides offline or save them as PDFs. The interface and guides support 15 languages.
