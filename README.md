# Grand Theft Milos VI

An add-on for [larp](https://git.larpcity.xyz/larpcity/larp): the **Milosity** mod menu (a renamed
[Kerosene](https://github.com/ACDevkit/Kerosene) with extras) and the **Milos larp build** (window title
"Grand Theft Milos VI", its own icon, and a Discord status showing the area you're in).

Nothing here contains game files. You need your own copy of the game.

**Step-by-step install guide: https://dis1nfect.github.io/grand-theft-milos-vi/**

## Install

1. Download **`GrandTheftMilosVI-Setup.cmd`** from the [latest release](../../releases/latest).
2. Double-click it. It installs the official larp version the release is made for (downloaded from
   [LarpCity's server](https://git.larpcity.xyz/larpcity/larp/releases), SHA-256 checked) and this add-on, then helps you
   point larp at your game folder.
   Already have larp? Drag your `Larp` folder onto the file instead.
3. Start `series-s.cmd` or `series-x.cmd` in the Larp folder. In game, **F5** opens Milosity
   (controller: RB + d-pad left).

Windows may warn about a downloaded `.cmd`: it is a short text file, open it in Notepad to see what it
does (it downloads `milos-setup.ps1` from this repository's latest release and runs it).

## Updates

Double-click **`UPDATE-MILOS.cmd`** in your Larp folder. Saves, settings, shader cache and mods stay.

The Milos larp build is made for larp's **Windows NVIDIA** build. On AMD or Intel Arc you get the
Milosity menu with the official larp.

## Licences

- larp: GPL-3.0-or-later. The Milos build's source is the `-source.zip` of each release
  (and `source\larp-milos.patch` in the add-on zip).
- Kerosene (MIT, ACDevkit and contributors), ViceHook (MIT, Ethan Aldrich), GTA VI NativeDB from
  ScriptHook VI (CC BY 4.0): licences in `mods\Kerosene\docs\licenses`.
