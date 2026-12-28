# Touch guide - Advanced

[All languages](README.md) · [Simplified](simplified-en.md) · Generals Δ 1.1.0

> [!IMPORTANT]
> We strongly recommend reading this guide before your first match. Practice moving the camera, selecting units and opening the command ring in a skirmish.

[Camera](#guide-1) · [Selection](#guide-4) · [Halo and cancellation](#guide-9) · [Control groups](#guide-12) · [Driving a Humvee](#drive)

## Before starting

Open Settings > Controls > Guide: Simplified or Advanced. Choose the guide language, then Read offline or Save PDF locally. These manuals describe the fixed presets; Applied controls describes the active configuration and selected object's commands. Guide language does not change voices.

## Custom controls

**Gesture:** Choose Simplified, Advanced or Custom in Controls and apply the choice. Reopen Applied controls after changes. Its list depends on active input, bindings and selection; timing values are milliseconds. The fixed manuals do not override custom bindings.

**Result:** Changing the profile never changes the original combat rules.

<a name="guide-9"></a>

## Halo and cancellation

![Halo and cancellation](ring.svg)

**Gesture:** With eligible units selected, hold a selected unit or empty ground for 200 ms, drag to a halo command and release. Return to the centre to cancel. Drag beyond the ring to draw a movement path. The ground shortcut belongs to the fixed presets; Custom uses its assigned bindings.

**Result:** The order applies to eligible selected units; choose a target when required.

**Example:** Open the halo, then cancel from its centre without issuing an order.

Only commands supported by the selected units appear in the halo. A dozer has no attack command. Mixed selections keep the original game eligibility rules.

## The six halo commands

**Gesture:** Icons: attack-move, guard, force attack, scatter, same type on map, force move.

**Result:** Guard accepts ground or an eligible friend; force attack uses original target rules; scatter is immediate.

**Example:** Choose guard and tap a friendly unit. Force move does not grant illegal movement.

## Path and formation

**Gesture:** Drag beyond the opened halo, draw the path and release; swipe up on selected-unit portraits to toggle formation.

**Result:** The drawn route queues movement waypoints only. It does not queue attacks or construction orders.

**Example:** Draw a route around a building, then enable formation.

<a name="guide-12"></a>

## Control groups

> **To save a group, keep your finger still on a number for 250 ms at the default speed. Tap the number to recall it.**

**Gesture:** Tap a number to select; hold still for 250 ms to save at the default speed; double-tap to select and centre; swipe it up briefly to view only. Swipe horizontally across a group number: right selects combat units on screen, left selects aircraft. Repeat in the same direction within 300 ms for the whole map. Group double-taps use 300 ms; the separate Army and Aircraft buttons use 350 ms. + adds groups and disables group double-tap centring. A single eligible production building can be assigned to a number.

**Result:** Viewing preserves selection. Displayed 10 is original group 0.

**Example:** Save two tanks in 1, then view the group without changing selection.

The group numbers 1–10 and + remain available without a selection. Save a tank factory to a number to recall it and train units quickly. Displayed 10 represents the original group 0.

## Combat units and aircraft

**Gesture:** Tap the Army button once for units on screen, or twice within 350 ms for the whole map. Use the Aircraft button the same way. Both buttons work without an existing selection.

**Result:** Army includes eligible ground units and aircraft; structures, builders and harvesters are excluded. Aircraft selects aircraft only.

**Example:** Double-tap Aircraft to select aircraft across the map.

## Addition mode

**Gesture:** Tap + beside the groups, then tap units or group numbers to add them. Tap + again to leave addition mode. Back cancels previews and clears the selection.

**Result:** While + is active, empty-ground taps do not issue movement orders.

**Example:** Add two soldiers to a selected tank, then switch + off.

<a name="guide-1"></a>

## Camera

![Camera](camera.svg)

**Gesture:** In both fixed presets, move two fingers to pan and pinch or spread to zoom. Drag four fingers horizontally to rotate, vertically to tilt, or tap four fingers to reset. Two-finger twisting is not implemented in this version.

## Tilt and reset

**Gesture:** Drag four fingers vertically to tilt; tap four fingers without moving to reset.

**Result:** Reset restores tilt, rotation and zoom while preserving location and selection.

**Example:** Reset only the top viewport in split view.

## Radar

**Gesture:** Tap the radar to move the camera when radar is available. Hold 200 ms and release to return to the command centre; swipe up to select the hero, down to select the next idle builder. Tap an alert marker to visit it.

**Result:** The active camera moves; hero and builder actions also select their unit.

<a name="guide-4"></a>

## Selection

![Selection](selection.svg)

**Gesture:** Tap a friendly unit or immediately drag a box with one finger.

**Result:** Selection replaces the previous selection unless + is active.

**Example:** Draw a box around two soldiers.

## Same type

**Gesture:** Double-tap an already selected friendly unit or its selected portrait within 300 ms to select matching units on screen. Choose Same type in the halo for the whole map. Custom bindings can differ.

**Result:** Eligible matching units are selected; the first tap selects immediately.

**Example:** Select all visible tanks of the same type.

## Clear selection

**Gesture:** Back closes chat or the general panel first. In gameplay it cancels pending commands, clears selection and leaves + mode without stopping units; with nothing to cancel it reaches the game menu. Advanced also supports holding empty ground for 200 ms then releasing, but the selected-unit ground halo takes priority. Simplified uses a 600 ms right-click hold where the halo does not take priority.

**Result:** Selection clears while existing orders continue.

## Move, attack and stop

**Gesture:** Tap ground to move, an enemy to attack, or the original Stop button to stop.

**Result:** Original orders execute only for eligible units and targets.

**Example:** Move a tank towards the flag, then stop it.

## Attack-move

**Gesture:** Tap three fingers without moving, then tap a destination with one finger; alternatively choose its halo icon.

**Result:** It executes once, then normal movement resumes.

**Example:** Send soldiers through the target field.

## Production and rally point

**Gesture:** Select the factory and tap ground for its rally point. Tap a unit icon once, or hold 200 ms to repeat every 200 ms.

**Result:** Only affordable, legal requests within queue capacity are accepted; release adds no extra click. Tap a command icon to inspect its immediate tooltip and perform its normal action. Unit production repeats while held; upgrades do not repeat. Cancel individual unit or upgrade requests by tapping their queue portraits. Disabled icons still obey funds, prerequisites and queue limits. Production presets request units in saved order and may only partly succeed; they do not queue buildings.

## Queue and upgrades

**Gesture:** Tap a queued portrait to cancel one request. Buy an upgrade from its icon; tap its queued portrait to cancel only that upgrade.

**Result:** Original queue and refund rules apply, without an extra confirmation dialog.

**Example:** Cancel the last soldier while leaving the others queued.

## Build and rotate

**Gesture:** Choose a building icon and touch its location; drag one finger to rotate and release to place. Cancel a preview by releasing over the HUD or pressing Back.

**Result:** A valid release places the building; rotation needs no initial hold.

**Example:** Rotate a barracks towards the field. Invalid placement never issues a substitute command.

## Construction, repair and sell

**Gesture:** Use the unfinished building’s cancel icon to cancel it; Stop only stops its builder. Order a builder to an unfinished or damaged building to resume or repair; use a suitable facility to heal. Sell with the original icon.

**Result:** Retail eligibility applies; Stop does not cancel the building, and Sell is immediate.

**Example:** Stop a builder, then order it to finish the same building.

## Enter and evacuate

**Gesture:** Select infantry and tap an eligible transport or building. The evacuation icon unloads all; tap a passenger portrait to unload one where supported.

**Result:** Original capacity and passenger restrictions apply.

**Example:** Load two soldiers into a Humvee, then unload one by tapping its portrait.

<a name="drive"></a>

## Driving a Humvee

Select at least one Humvee. You can include ambulances, but no other unit types. Tap the drive button and drag the joystick on the left. The camera follows the vehicles. Release to stop.

## Abilities and targeting

**Gesture:** Tap an ability icon then its target, or drag the icon directly to a target and release. Move an area preview and release. Return to the HUD or press Back to cancel. Switch weapons with the original icon.

**Result:** An invalid target keeps the command equipped; a valid release executes without extra confirmation.

**Example:** Try an invalid ability target, then choose a valid one.

## Special powers

**Gesture:** Steer Particle Cannon with ground taps; place and rotate Sneak Attack like a building. Open the general’s star and buy an upgrade with original points.

**Result:** Back closes the general panel first. No selectable flight angle is promised for normal A-10 or Carpet Bomb.

**Example:** Buy an available star-panel upgrade, then close the panel with Back.

## Split view and input boundaries

**Gesture:** Touch actual HUD cards to use them; transparent gaps between cards can reach the battlefield. Start in the intended split viewport; selection is shared. A second finger cancels a selection box or uncommitted drag and starts camera control when available. Lift all fingers before the next gesture. Focus loss cancels uncommitted input; it does not guarantee that an online match pauses.

**Result:** A gesture remains with its starting viewport. Releasing a two-finger camera gesture never commits an equipped ability or building.

## Production presets

**Gesture:** Save up to three presets per army and factory type in settings; edit type order, counts and name. Tap a saved preset in the selected factory.

**Result:** Legal requests may be accepted partially, in saved order; there is no redistribution or automatic retry.

## Keyboard and mouse

**Gesture:** Select them in control settings after connecting. German Leikeze QWERTZ is independent of game language. Use the applied hotkey table; do not swap Y and Z twice.

**Result:** Device loss releases held inputs and uncommitted drags, returning to saved touch controls without sending Stop. Reconnection does not select hardware automatically.

**Example:** After mouse disconnection, continue by touch and manually reselect hardware when it returns.

## Chat and disconnections

In multiplayer, tap the speech bubble, choose Everyone or Allies, type and Send. Close or Back dismisses input. The disconnect screen has its own chat and player vote buttons; Back closes its chat input first. A disconnected peer may not receive a message. Groups and diagnostic counters are hidden over that screen. Connection readings do not prove who caused a failure.

## Phone buttons and menus

During a match with the game focused, press and release Volume Up three times within 1.2 seconds to open connection quality. Each press must be short (at most 500 ms); holding/repeating is not a shortcut. Normal volume adjustment still works. Back closes this panel first. Drag menu lists vertically to scroll; a drag does not select a row. Tap a row to select it. Read long guides by scrolling vertically.

## General promotions

Tap the star to open the promotion panel. Spend available points by tapping an eligible power. Gold marks available choices, grey marks locked choices, and a green check marks purchased powers. Rank, prerequisites and available powers depend on the selected general. Back closes the panel.

## Add a map

1. Save the .map or .zip file on your phone. If the map has images or other files, keep them together in the ZIP.
2. Open Android settings in the game and tap Add a map.
3. In Downloads, hold a file to select multiple maps, or choose a map pack ZIP. Keep each map and its files in its own folder inside the ZIP.
4. When the map name appears, close and reopen the game. Choose Skirmish and select your map.

---

[All languages](README.md) · [Simplified](simplified-en.md)
