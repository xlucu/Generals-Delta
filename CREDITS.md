# Credits

**Generals Δ**, formerly HQ General, is maintained by Xlucu. The Android work covers touch commands, production and group controls, display and lifecycle integration, file and map import, illustrated guides, frame pacing, shadows and pathfinding. The Android lobby, match service, phone profiles, reconnect handling and voice controls are specific to this project.

- **Electronic Arts and the original developers** — [Command & Conquer: Generals – Zero Hour engine](https://github.com/electronicarts/CnC_Generals_Zero_Hour). The source release uses GPLv3 with EA's additional terms. Original PC game data must be supplied by the player.
- **The Generals engine and port communities** — [TheSuperHackers](https://github.com/TheSuperHackers/GeneralsGameCode), [GeneralsX](https://github.com/fbraz3/GeneralsX), and [tarek369's Android port](https://github.com/tarek369/GeneralsZH-Android). The Android rendering work also draws on [DXVK Native](https://github.com/Joshua-Ashton/dxvk-native) and [l3ad3r1 Android renderer integration](https://github.com/l3ad3r1/GeneralsZH-Android) and [d3d8to9](https://github.com/crosire/d3d8to9).
- **Earlier porting and input work** — [Fighter19](https://github.com/Fighter19/CnC_Generals_Zero_Hour), [ammaarreshi](https://github.com/ammaarreshi/Generals-Mac-iOS-iPad) and [wingear](https://github.com/wingear/GeneralsZH-Android-OpenGL-ES).
- **Community game fixes** — The Android importer adapts selected changes from [TheSuperHackers' GeneralsGamePatch2](https://github.com/TheSuperHackers/GeneralsGamePatch2/tree/b8e104395cb049ddcc822430cad4dd44fdbf32ff). The matching source archive documents the selection in `components/community-patch`.
- **Localization** — [MYSOREZ's Android port](https://github.com/MYSOREZ/GeneralsZH-Android-Port) for language resources. Font licenses and provenance are included with the application.
- **Runtime libraries** include SDL, SDL_image, FreeType, OpenAL Soft, GameSpy SDK, GLM and FFmpeg. The startup movie is imported from the player's PC files. ZeroTier One is an independent networking app.

## Command hotkeys

Classic follows the original English Zero Hour command keys. Thank you to **Leikeze** and **Legionnaire** for the community presets. Generals Δ keeps its existing Leikeze German ZH 1.5 assignments. The English presets follow the Zero Hour key assignments distributed by [GenPatcher](https://legi.cc/genpatcher/). Their version names come from the [GenPatcher changelog](https://www.moddb.com/mods/genpatcher/downloads/genpatcher-v208).

The Android preset table contains command identifiers and key assignments. The game reads unit names and icons from the player's own files. [Compare the presets](HOTKEYS.md).

## The Command Update · 1.2.0

Thanks to **TheSuperHackers**, including **Stubbjax**, **bobtista**, **tintinhamans** and the other contributors to [GeneralsGamePatch2](https://github.com/TheSuperHackers/GeneralsGamePatch2/compare/1.0.1...1.1.0). The [65-item change list](PATCH-NOTES.md) follows the [Generals Online announcement](https://www.generals.online/updates/121826) and links the individual contributions. The Demo sound correction includes [the follow-up to the original fix](https://github.com/TheSuperHackers/GeneralsGamePatch2/pull/224).

The mobile adaptation applies the changes during import of player-supplied data. The Helix's initial bomb readiness also required Android engine work. The upstream patch and this Android application have independent version numbers.

## Generals Online

Thank you to [Community Outpost and the Generals Online contributors](https://www.generals.online/about). Two engine fixes by **tintinhamans** were already present in the previous Android release and remain in this version.

- [Keep tree rendering inside the grid](https://github.com/community-outpost/genonline-client/commit/01cdd0cade9fcfc25b98e60c7919e078715744a6) in `W3DTreeBuffer.cpp`.
- [Check for a missing rider before reading its tint](https://github.com/community-outpost/genonline-client/commit/03b457c42c285c9ff9da931e99e01e0ed5183443) in the Overlord tank and truck drawing code.

The [Quick Match map minimum and rating views](https://www.generals.online/updates/081326) and [player and room actions](https://www.generals.online/updates/120626) informed the mobile design. We implemented these features for touchscreens and our own service. Android players have separate accounts, rankings and matches. Generals Online does not operate or endorse this project.

See the [third-party notices](THIRD-PARTY-NOTICES.md) for the licenses that accompany this release.
