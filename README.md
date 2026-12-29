# Hello Neighbor VR

A from-scratch **PCVR mod** for the Steam version of **Hello Neighbor** (UE 4.20.3), featuring native OpenXR 90 Hz stereo rendering, 6DoF head tracking, VR hands, and physical world interactions.

---

## Features

- **Native OpenXR Stereo & 6DoF Head Tracking:** True per-eye asymmetric projection and 90 Hz frame pacing, with an un-stretched wide single-eye spectator mirror on your PC monitor for easy recording/streaming.
- **VR Hands:** Uses the game's own hand mesh with 5-finger analog Trigger/Grip curling.
- **Physical World Interactions:**
  - Grab, hold, and throw items with real hand velocity (dual-wielding supported).
  - Physically push/pull doors, cabinets, fridges, wardrobes, and sliding drawers.
  - Use held items with the Trigger (e.g., keys on locks, crowbars, flashlights).
  - Toggle wall light switches with the Trigger.
- **VR Comfort & Collision:** Headbob removed, slim VR capsule hitbox.
- **Clean Menu & Startup Experience:** Displays a custom VR logo in a pure black void during startup, loading, Main Menu, and Pause Menu while keeping menus flat and usable on your PC screen.

---

## Requirements

- A legally owned **Steam** copy of *Hello Neighbor*
- An **OpenXR**-compatible PCVR headset (Oculus Rift / Quest Link / SteamVR / Virtual Desktop)
- **UE4SS** (Unreal Engine 4 Scripting System) v3.x (x64) (Automatically installs itself in the game files on launch)

## Controls (Oculus Touch / OpenXR)

| Input | Action |
| :--- | :--- |
| **Left Thumbstick** | Move |
| **Right Thumbstick** | Snap Turn |
| **Grip / Trigger** *(empty hand)* | Grab items, open/close doors, drawers, and cabinets |
| **Trigger** *(holding item)* | Use item (keys on locks, crowbar, flashlight) |
| **Trigger** *(near switch / bed / wardrobe)* | Toggle light switch / Hide / Exit hiding |
| **A** *(Right)* | Jump |
| **B** *(Right)* | Crouch |
| **F3** *(Keyboard)* | Toggle PC spectator mirror |
| **F10** *(Keyboard)* | Re-center VR logo void |
