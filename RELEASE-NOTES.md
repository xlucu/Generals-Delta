# Generals Δ 1.1.0 for Android

**Generals Δ 1.1.0** lets you host a match, find a ranked opponent and talk to your team without leaving the game.

> [!IMPORTANT]
> **We strongly recommend reading the [touch controls guide](controls/README.md) before your first match.** Try moving the camera with two fingers, selecting units with one and holding a selected unit to open the command ring. Practice these gestures in a skirmish first.
>
> [English](controls/simplified-en.md) · [العربية](controls/simplified-ar.md) · **[All 15 languages · Simplified and Advanced](controls/README.md)**

## Install or update

Download **HQ-General.apk** from the [release assets](https://github.com/xlucu/Generals-Delta/releases/latest). You need an ARM64 phone with Android 7.0 or newer, Vulkan 1.1 and an up-to-date System WebView.

- **New players** need their own PC game files for both *Generals* and *Zero Hour*. Copy both folders into one parent folder, tap **Choose game folder** and select that parent. Start with **Android settings → Controls → Guide: Simplified → Read offline**.
- **Returning players** can install over the previous public release. Keep your app data. The separate test app stores its own saves and device sign-in key.
- **Playing with friends?** Update every phone to this release and use the same maps and game files. Multiplayer connects Android phones only.

## Meet in the lobby

Open **Multiplayer → Online**. Create a room for 2–8 players or join with an eight-character code. Add a password for a private match. The lobby works without an external VPN.

- **Quick Match** offers casual and ranked 1v1. Choose at least 8 of 12 maps. Guests can play casual matches. Sign in for monthly and all-time Elo and recent results.
- **Profiles** support avatars, friends, invitations, blocking and messages between friends. Where Google linking is available, check for **Google linked** before relying on it for account recovery.
- **Voice chat** starts from the microphone beside the aircraft. Choose **My team** or **Everyone**. Players hear others on the same channel. Tap again to mute.
- **Team play** gives you two ways to leave. **Withdraw** transfers units, buildings and funds to the surviving ally named on screen. **Surrender** removes your army.

## Controls and match stability

Hold a number for a quarter of a second at the default setting to save a group. Tap to recall it. Hold a production button to queue units. In match setup, **Send** now sits above the keyboard.

If the connection drops, **keep the match open**. The phone can try again even after an interrupted return. Recovery depends on the network and retained orders. It can take up to 45 seconds from the last confirmed progress. A unanimous removal vote can end the wait early. The game waits for fresh match updates before confirming that you are back.

The engine checks simulation compatibility before a match. Vulkan fixes cover concurrent use of graphics pipelines and writes to the state cache. Ten recovery notices follow the selected language across all 15 supported languages. Most other lobby controls use English or Arabic.

## Community hosting

We estimate **around 50 online matches per day across all players** on our current free hosting, assuming 30-minute 1v1 games. Longer matches, more players or relayed voice can reduce capacity. If you can provide hosting, [contact Xlucu](mailto:xlucugamer@gmail.com) with the regions, bandwidth and duration you can offer. Hosting support gives no in-game advantages.

## Source and acknowledgments

Use **HQ-General-source.zip** for the matching engine source and build instructions. **SHA256SUMS.txt** contains the checksums for both downloads. GitHub’s automatic archives contain the repository documentation and artwork only.

[Generals Online](https://www.generals.online/about) inspired the mobile lobby, [Quick Match map selection and monthly ratings](https://www.generals.online/updates/081326). Thank you to **tintinhamans** for the [tree rendering](https://github.com/community-outpost/genonline-client/commit/01cdd0cade9fcfc25b98e60c7919e078715744a6) and [Overlord rider](https://github.com/community-outpost/genonline-client/commit/03b457c42c285c9ff9da931e99e01e0ed5183443) fixes carried forward from our earlier build. The importer also retains selected [GeneralsGamePatch2](https://github.com/TheSuperHackers/GeneralsGamePatch2) changes by TheSuperHackers. Generals Δ runs its own Android service with separate accounts and rankings. There is no PC cross-play.

[Online guide](ONLINE.md) · [Privacy](PRIVACY.md) · [Credits](CREDITS.md) · [Report a problem](https://github.com/xlucu/Generals-Delta/issues) · [Contact Xlucu](mailto:xlucugamer@gmail.com)

This is a free, independent modification of the released engine. EA has not endorsed and does not support this product. [Engine license and EA additional terms](LICENSE.md).
