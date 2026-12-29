# Sci-Fi Portal — Unreal Engine C++

An early prototype of a portal-based level transition mechanic, developed in C++ in an ArenaShooter test environment adapted for a single local player.

This project was my starting point for exploring how to travel between separate Unreal Engine levels, preserve a destination identifier and control where the player arrives.

> [!IMPORTANT]
> **This is the original prototype, preserved as a development milestone.**
>
> I have since revisited the concept and developed a more robust C++ portal system for my game jam project, **A Soul in Three**.
>
> [Explore the updated Bidirectional Level Transitions showcase](https://github.com/WonderCoderess/bidirectional-level-transitions-unreal-cpp) · [Watch the new demo on YouTube](https://youtu.be/QzJipN2WK8M)

## Original Demo

[▶ Watch the original portal demo on YouTube](https://youtu.be/6hkQV0Xnbpk)

## Prototype Features

- Player detection through a box overlap trigger.
- Two-way travel between independently configured levels.
- Niagara particles and audio for portal activation.
- Configurable delay before loading the destination level.
- Protection against repeated activation during a transition.
- Destination portal identifiers carried between levels through a custom GameInstance.
- Portal-specific arrival positions selected by a Blueprint GameMode using tagged PlayerStart actors.

## Scene Preview

### Portal Placement in the Test Arena

![Portal placement in the test arena](screenshots/screenshot-01.png)

### Player Approaching the Portal

![Third-person gameplay view of the portal](screenshots/screenshot-03.png)

### Activation Effect

![Blue Niagara activation effect](screenshots/screenshot-04.png)

## Original System Design

The initial approach combined a C++ portal actor with Blueprint-based spawn selection. Entering the trigger started the activation sequence, followed by a delayed level transition. The GameInstance retained the destination identifier while the target level loaded.

### Portal Configuration

![Original BP_Portal components and configuration](screenshots/screenshot-02.png)

### Destination-Based Spawn Selection

![Original ChoosePlayerStart Blueprint](screenshots/screenshot-05-chooseplayerstart.png)

The prototype used tagged PlayerStart actors to distinguish regular player starts from portal arrival points. It was an important first step towards understanding how Unreal Engine handles player spawning across level changes.

## Prototype Update — October 28, 2026

### Portal Travel Confirmation UI

I later added a confirmation menu so the player could decide whether to travel or remain in the current level.

[▶ Watch the original UI confirmation showcase on YouTube](https://youtu.be/ePFBZXJpI28)

- Entering the trigger displays the confirmation menu.
- Gameplay input is temporarily disabled while the player makes a decision.
- **Travel** starts the transition sequence.
- **Stay** returns control to the player without changing levels.

### Portal Configuration

![Portal with the confirmation widget assigned](screenshots/screenshotUI-01.png)

### Widget Layout in the Designer

![Original portal confirmation widget design](screenshots/screenshotUI-02.png)

### Confirmation Menu During Gameplay

![Portal confirmation menu displayed in the test arena](screenshots/screenshotUI-03.png)

## From Prototype to Bidirectional Level Transitions

Getting a portal to work in a controlled test environment was only the beginning. I wanted to take the concept further, particularly when it came to destination configuration, player spawning and handling cases where a transition does not go as expected.

In the next iteration, I developed the system further in **A Soul in Three**, a game jam project created around the keywords **Deer, Fern and Pharaoh** as part of the LABA IT Full Stack Unreal Developer course (5th edition).

The updated system includes:

- C++ GameMode logic for resolving destination portals and player spawn transforms, replacing the earlier reliance on tagged PlayerStart actors for portal arrivals.
- Configurable portal IDs, destination levels and arrival points.
- Camera fades and input handling during transitions.
- Configuration validation, diagnostic logging and fallback handling for missing destinations and failed spawns.
- Integration with the project's save/load system.
- Tests of forward and return travel across multiple levels, including in a packaged executable.

The new showcase demonstrates the route **Deer ↔ Pharaoh ↔ Fern**, with multiple portals in the middle level and the ability to travel back.

### Updated Project

[Explore the updated Bidirectional Level Transitions showcase](https://github.com/WonderCoderess/bidirectional-level-transitions-unreal-cpp) · [Watch the new demo on YouTube](https://youtu.be/QzJipN2WK8M)

[Watch the full showcase on YouTube](https://youtu.be/QzJipN2WK8M)

## Repository Status

This repository is now a visual record of the original prototype. The earlier C++ source files have been removed from the current version because they no longer reflect the approach I use in the revised system.

The screenshots and original demonstrations remain here to document the development process. For my current approach to portal-based level transitions, see the updated repository linked above.

This repository is not a standalone Unreal Engine project or a reusable plugin.

## Asset Credits

- Portal model: [Sci-fi Portal](https://www.fab.com/listings/f20beba3-c436-4a5e-8f57-69219a378577) by **Sousinho Games**.
- Portal VFX: [Free Magic Niagara](https://www.fab.com/listings/d0fe50c4-6ebe-40d5-b78a-56960832f49e) by **Lord Enot Store**.
- Portal audio: [Science Fiction Teleportation Sound Effect](https://freesound.org/people/Mastersoundboy2005/sounds/761012/) by **Mastersoundboy2005** (Freesound).
- UI graphics: [UI Pack – Sci-Fi](https://kenney.nl/assets/ui-pack-sci-fi) by **Kenney**.
- UI audio: [Sci-Fi UI Button Sound 019](https://freesound.org/people/crash_358/sounds/615543/) by **crash_358** and [Scifi Inspect Sound UI or In-Game Notification 01](https://freesound.org/people/lilmati/sounds/657945/) by **lilmati**.
- Menu background: AI-generated artwork, included as `portal-ui-background.png`.

Third-party assets should be obtained from their original listings and used according to their respective licenses.

## Author

**WonderCoderess**

[GitHub](https://github.com/WonderCoderess)
