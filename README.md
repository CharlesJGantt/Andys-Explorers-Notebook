# Andy's Explorer's Notebook

[![Andy's Explorer's Notebook — persistent exploration journal for Minecraft Bedrock](Andys-Explorers-Notebook-Hero-16x9.png)](https://www.curseforge.com/minecraft-bedrock/addons/andys-explorers-notebook)

**A persistent Survey Marker, coordinate journal, and physical archive add-on for Minecraft Bedrock.**

Andy's Explorer's Notebook turns the places you discover into a lasting record of your world. Build a permanent Survey Marker at a cave entrance, village, portal, base, structure, landmark, or other meaningful site, then use the craftable leather Notebook on its Lodestone to record the exact coordinates, dimension, Minecraft day, category, site name, optional Waystone status, and your own field note.

Every entry is stored persistently in the world and presented through an immersive, signed-book-style two-page interface. Losing or destroying the physical Notebook does not erase the log: craft another one and the player's complete collection returns. Optional numbered archive volumes create real signed books that can be shelved, preserved, or shared while the living Notebook continues to retain every recorded location.

![Minecraft Bedrock](https://img.shields.io/badge/Minecraft%20Bedrock-26.40%2B-3C8527)
![Release](https://img.shields.io/badge/release-v1.0.0-6f42c1)
![Stable APIs](https://img.shields.io/badge/APIs-stable-0078D4)
![Experiments](https://img.shields.io/badge/experiments-not%20required-2ea44f)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)

## Download

**Recommended:** [Download Andy's Explorer's Notebook from CurseForge](https://www.curseforge.com/minecraft-bedrock/addons/andys-explorers-notebook)

**GitHub mirror:** [Download version 1.0.0](Andys-Explorers-Notebook-v1.0.0.mcaddon)

**SHA-256:** `21B3018C08052D32DDB4306CE70D70F2BD2A1093A714EAD4DDE66A23E2644A55`

## Features

- Persistent per-player exploration records stored in the world
- Records retained if the physical Notebook is lost or destroyed
- Immersive two-page Minecraft book presentation with compact entries
- Exact coordinates, dimension, Minecraft day, site name, category, note, and marker condition
- Survival-built Survey Markers with automatic validation and repair tracking
- Randomized vanilla Amethyst Bud break sound on validation and repair
- Ten built-in categories plus five configurable Custom Categories
- Optional Waystone Present notation
- Dark Oak Explorer's Archive Bookshelf with six visible book positions
- Optional sequential signed archive volumes of up to 49 entries each
- Archive printing that remembers the last printed entry and prints only newer records
- Shareable physical archive books that never replace the Notebook's master log
- World settings through the Behavior Pack gear and personal settings inside the Notebook
- Standard graphics and Vibrant Visuals/PBR support
- Multiplayer, Realm, and compatible Bedrock server support
- Stable Script APIs with no cheats or experimental toggles required for normal use

## Requirements

- Minecraft Bedrock 26.40 or newer
- Both included packs active on the world

The `.mcaddon` imports the Behavior Pack and Resource Pack together. No separate dependency is required.

## Installation

1. Download the official `.mcaddon` from CurseForge or the GitHub mirror above.
2. Open it with Minecraft Bedrock and wait for both packs to import.
3. Create a world or edit an existing world.
4. Open **Behavior Packs → My Packs**.
5. Activate **Andy's Explorer's Notebook BP**.
6. Confirm that the linked Resource Pack is also active.
7. Use the active Behavior Pack's gear if you want to change world-wide features.
8. Enter the world and craft the Explorer's Notebook.

On a Realm or Bedrock server, activate the add-on on the world before uploading or launching it. Back up important worlds before installing or updating any add-on.

## Crafting the Notebook

Combine these items in any arrangement at a Crafting Table:

- 1 Book & Quill
- 1 Compass
- 1 Lodestone

## Survey Marker

Build this exact vertical structure:

| Position | Required Block |
| --- | --- |
| Top | Chiseled Stone Bricks with a normal wall sign attached to any side face |
| Middle | Lodestone — interact with this block using the Notebook |
| Bottom | Stone Bricks |

When the completed structure validates, Minecraft displays a green confirmation and plays a randomized Amethyst Bud break sound. Use the Notebook directly on the middle Lodestone, enter the site's name, category, and note, then save the record.

If any required marker part is broken later, its entry changes to **Needs Repair** without losing any saved information. Restoring the exact structure returns it to **Verified**.

## Reading the Notebook

Use the Notebook in the air to open its custom signed-book-style interface. Each paper page fits up to two compact survey records. Native-style corner arrows turn spreads, and the small gear opens personal Waystone and Custom Category settings.

The custom Notebook has no 49-entry cap. New entries continue through additional pages and remain stored in the world even when the physical Notebook is destroyed.

## Physical Archive Volumes

Craft the Explorer's Archive Bookshelf with a Chiseled Bookshelf, Compass, and Ink Sac in any arrangement. Carry Book & Quill items, then use the Notebook on the shelf to print only entries recorded since the previous successful print.

Each numbered signed volume holds up to 49 entries and consumes one Book & Quill. Printing is optional: the Notebook always retains the complete master log. Archive copies can be stored in the six-slot Explorer's Archive Bookshelf, placed in regular Chiseled Bookshelves, or shared with other players.

## Complete Documentation

The [GitHub Wiki](https://github.com/CharlesJGantt/Andys-Explorers-Notebook/wiki) includes:

- Installation and Quick Start
- Complete User Guide
- Exact Survey Marker construction and validation
- Notebook pages, categories, Waystone notation, and settings
- Archive Bookshelf and sequential volume printing
- World-owner settings
- Troubleshooting and frequently asked questions

## World Settings

The Behavior Pack gear provides enabled-by-default world controls for:

- Waystone Present notation
- Player Custom Categories
- Signed archive volume printing
- Survey Marker validation and repair messages
- Amethyst validation sound

These world settings do not erase existing entries or personal category information.

## Commands

The add-on adds no custom commands. Normal use requires no cheats or operator permissions.

Operators may use vanilla commands for testing:

```text
/give @s andys_explorers_notebook:explorers_notebook
/give @s andys_explorers_notebook:explorers_archive_bookshelf
```

## Support and Creator

Created and published by **AndyTheMakerMC**.

- Website: [AndyTheMakerMC.xyz](https://AndyTheMakerMC.xyz)
- YouTube: [@AndyTheMakerMC](https://www.youtube.com/@AndyTheMakerMC)
- Twitch: [@AndyTheMakerMC](https://twitch.tv/AndyTheMakerMC)
- X: [@AndyTheMakerMC](https://x.com/AndyTheMakerMC)
- TikTok: [@AndyTheMakerMC](https://www.tiktok.com/@AndyTheMakerMC)
- Instagram: [@AndyTheMakerMC](https://www.instagram.com/AndyTheMakerMC)
- Support: [Ko-fi](https://ko-fi.com/andythemaker) or [direct contribution](https://buy.stripe.com/4gM4gz0qu0xwgxw0IfcMM00)

## End-User and Content Creator Permission

Players may use an official, unmodified release in personal worlds, multiplayer worlds, Realms, and servers. Content creators may use, review, showcase, and record the official, unmodified add-on in original gameplay content, including monetized videos and livestreams. Credit and an official project link are appreciated.

Normal automatic delivery of the official, unmodified add-on to players joining an authorized world, Realm, or server is permitted.

## License

**All Rights Reserved. Copyright © 2026 Andy / AndyTheMakerMC.**

No permission is granted to offer the add-on as a separate download or to redistribute, reupload, rehost, mirror, resell, sublicense, bundle, repackage, modify and publish, translate, adapt, decompile, disassemble, reverse engineer, extract, or reuse the add-on, its source code, documentation, branding, textures, models, or artwork. Derivative works and incorporation into another add-on, pack, application, website, download, or project require prior written permission.

The end-user and content-creator permissions above allow normal use and display of an official, unmodified release. They do not transfer ownership or grant permission to distribute, modify, reverse engineer, or rehost project files.

The promotional artwork is original AI-assisted concept artwork directed for this project and is not an in-game screenshot.

Minecraft is a trademark of Microsoft Corporation. This project is not affiliated with, endorsed by, sponsored by, or associated with Microsoft or Mojang Studios.

![Andy's Explorer's Notebook project icon](Andys-Explorers-Notebook-Icon-1x1.png)
