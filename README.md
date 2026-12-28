# UNDERLAB

A mobile- and VR-oriented browser prototype for the UNDERLAB game concept.

## Run it
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish, then open the Pages URL on Android or Meta Quest Browser.
5. Tap the VR button while using a supported VR browser/device.

## Current prototype
- Original primitive-based furry gorilla-like player placeholder.
- A-Frame WebXR scene and VR entry button.
- Desktop keyboard/mouse movement and mobile touch joystick/buttons.
- Starter laboratory lobby, portals, basic roaming creature, disguised Mimic placeholder.
- Category-based mod menu mock-up: Punch, Teleport, OP, Size, Sandbox, Visual.
- Level/XP/Nuts HUD and Level 40 Mimic unlock messaging.

## Important limitations
This is **Phase 1**, not the complete multiplayer game. The current build does not yet include authoritative online multiplayer, saved accounts, finished custom character meshes/rigging, complete controller collision locomotion, all maps, or the full monster/game-mode roster. The visible hand-push code is an early prototype and needs device testing and refinement. Do not treat client-side menus as secure permissions.

## Planned phases
1. **Foundation:** WebXR scene, player placeholder, input modes, lab lobby.
2. **Locomotion and character:** proper controller collision, hand-push physics, custom model/animations.
3. **World and monsters:** complete Base, all six roaming enemies, Level 40 Mimic.
4. **Modes:** Be the Monster, Don't Splash, PVP, Sandbox.
5. **Menus and progression:** complete mod computer, pets, shop, XP/Nuts saving.
6. **Multiplayer and security:** server-authoritative networking, moderation, anti-cheat, persistence.

## Technology
- A-Frame 1.7.0 loaded from its public CDN.
- WebXR where supported by the browser and device.
- No APK required for the browser prototype.
