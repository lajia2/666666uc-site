---
title: "Project Zomboid B42 How to Fish: Rods, Bait & Reeling"
description: "Project Zomboid B42 how to fish: the rods and bait you need, the line-tension minigame, dawn and dusk bonuses, distance rules and the odds in the game files."
date: 2026-12-28
lastVerified: 2026-12-28
lastmod: 2026-12-28
draft: false
games: ["Project Zomboid"]
game: "Project Zomboid"
genre: "Survival"
categories: ["Guides"]
tags: ["Build 42", "Fishing", "Skills", "Survival"]
author: "666666UC"
cover: /images/covers/pz-b42-fishing.webp
coverAlt: "Project Zomboid official storefront background in dark blue showing faint isometric buildings fences and scattered figures"
imageCredit: "Official storefront background via Steam (Project Zomboid, The Indie Stone)"
platform: "PC"
version: "Project Zomboid Build 42.18.0 (fishing documentation)"
keywords: ["project zomboid b42 how to fish", "b42 fishing rod", "b42 fishing bait", "project zomboid fishing minigame", "b42 fishing tackle", "project zomboid fishing skill"]
---

# Project Zomboid B42 How to Fish: Rods, Bait, Reeling and Line Tension

**Project Zomboid B42 how to fish** comes down to three things: a rod, bait, and managing the line's tension while the fish fights. The Build 42 fishing overhaul replaced the old click-and-wait loop with a reeling minigame and procedural fish groups, so advice written for Build 41 often gives the wrong controls. This page sticks to the English-language PZwiki fishing documentation (page version 42.18.0, updated 14 November 2026) and the developer comments in the game's `fishing_properties.lua`, and says plainly where the documentation is still behind the live build.

{{< figure src="/images/screenshots/pz-b42-fishing/1.webp" alt="Project Zomboid official screenshot of a snowy riverside house with a wooden pier extending into the green water" caption="A riverbank pier in the official Project Zomboid screenshots illustrates the kind of water tile fishing uses; the image does not show the fishing minigame or a rod." >}}

## What you need before casting

PZwiki's mechanics section states: "To begin fishing, a fishing rod and some bait are required; then a player has to enter the combat stance next to a body of water and use the targeting cursor to cast the line." It adds that "Casting the line at the ripples in the water has the best chance of catching fish" and that "To catch a fish, bait is needed; otherwise, only the trash will be obtained."

| Category | Items in the fishing documentation |
|---|---|
| Rods | Fishing Rod, Fishing Rod with Twine Line, Crafted Fishing Rod, Crafted Fishing Rod with Twine Line (each 0.4 encumbrance) |
| Insect bait | Worm, cockroach, cricket, grasshopper, maggots and other insects; worms are the common find when digging or removing grass |
| Fishing Tackle | Reusable, has durability, higher chance of a fish instead of trash; the wiki advises conserving it until your Fishing skill is mid range or higher |
| Little Bait Fish | Caught while fishing or with a fishing net; can only catch pike, has a 50% chance of more junk, and is consumed |
| Fishing net | Used to catch bait fish rather than food fish |

Maggots and fish fillets are described as the easiest bait to stockpile in large numbers without looting or foraging — the former from zombies, the latter from cutting up fish. Worms are consumed on every cast even when you reel in trash like socks. Both the [B42 traits guide](/guides/project-zomboid/pz-b42-traits/) and the occupation tables note that the Fishing Guide occupation and Angler trait start you with Fishing skill, which changes the odds below.

## The Build 42 fishing minigame

The wiki describes a tension meter above the character: "Upon casting a line, the player will see a meter appear above the character. This meter shows how much tension the fishing line has. If there is too much tension, the line may degrade or even snap." The minigame has only two controls — **mouse left reels in the line, mouse right unreels it and gives slack**. You know something bit when the character arches backwards and starts working the rod.

Fish tug against the line to break free. When that happens you slacken the line to stop it snapping, then reel again once tension drops; the wiki calls the result "a battle between the player and the fish". You can roughly read the catch from the tension: trash has virtually none, while bigger fish fight harder. Keep the fishing site clear of zombies and read the skill books, which the wiki says makes the skill quick to level even from zero.

Officially, the Build 42 feature list describes a "Fishing overhaul" with "procedural determination of fish groups' locations, sizes, and behaviors" and notes that "Fishing zones react to noise and can be attracted with chum", alongside a new fishing minigame by Aiteron. That is the developer-level description; the detailed control wording above is wiki documentation.

## Time, weather and distance modifiers

These are the wiki's own Tips, quoted closely because the numbers matter:

| Factor | Documented effect |
|---|---|
| Dusk 18:00–21:00 and dawn 04:00–07:00 | "will also provide a buff towards catching fish" |
| Cast 8+ tiles from shore | Avoids the "near shore" penalty, which "halves the chances of a medium or large fish, and doubles how long it takes to get a bite"; piers do not count as near shore |
| Cast more than 3 tiles from your character | Avoids a 3x penalty to bite time |
| Rain | Fish bite more quickly |
| Fog or windy weather | Fish bite less often |
| Zombies at the site | Strongly recommended to keep the site clear |
| Skill books | Make the skill fast to level from zero |

These are the reliable English-language modifiers. Anything beyond them — for example a specific winter percentage — is not in the English documentation we verified and is not asserted here.

## What the game files say about odds

The fishing documentation cites developer comments in `projectzomboid\media\lua\shared\Fishing\fishing_properties.lua`. Those tables are useful when you want to know why two casts behave differently:

| Table | Documented values |
|---|---|
| Fish population near bobber | 0 → 0.1; 1–9 → 0.5; 10–25 → 1.0; 26 or more → 1.5 |
| Hook multiplier | Paperclip 0.8; Nails 1.0; Fishing Hook 1.2; Forged Fishing Hook 1.2; Bone Fishing Hook 1.2 |
| Size distribution with live bait | 50% small, 30% medium, 20% big |
| Size distribution with Fishing Tackle | 60% small, 25% medium, 15% big |
| Fish sizes | Three types — little, medium, big; each fish has a minimum and maximum size |
| Hunger reduction | Based on fish weight: weight × 10 (example: 2 kg × 10 = 20 hunger reduction) |

Treat these as game-file data, not as a promise about the current live build: the wiki page is marked 42.18.0 while the stable build listed on PZwiki at the time of checking is 42.22.2 (9 November 2026).

## About seasons in B42 fishing

The search phrase "Project Zomboid B42 how to fish" often arrives with season questions, and the honest answer is that the English-language fishing documentation we verified gives **no seasonal catch-percentage table**. It documents dusk and dawn, rain, fog and wind, and the near-shore and distance rules above. Some community guides in other languages publish month-by-month percentages; those are not an official English source and are not repeated here. If your server runs a modded calendar or custom sandbox settings, check the current build's own documentation before trusting any season number.

The wiki itself carries two maintenance notices — "Needs information about current fishing minigame and fish available to be caught now" and "Contents need to be brought up to date with Build 42" on the fish section — so this page deliberately omits a B42 fish-species list and any claimed catch rates for individual species. **The Indie Stone has not published** a species-by-species catch table in the sources checked.

## Common failures and fixes

- **Only socks and boots.** You cast without bait, or with bait that raises the junk chance; the wiki says bait is required to catch a fish, and Little Bait Fish has a 50% chance of more junk.
- **The line snaps.** Too much tension; give slack with mouse right when the fish tugs, then resume reeling.
- **Nothing bites for ages.** You are within the near-shore penalty or too close to your character — cast 8+ tiles from shore and more than 3 tiles from yourself.
- **Only small fish.** The near-shore penalty halves medium and large fish chances; Fishing Tackle also skews the size distribution toward small fish (60%).
- **Zombies interrupt the session.** Fishing near water makes noise; the wiki recommends keeping the site free of zombies, and the Build 42 feature list says fishing zones react to noise.

For base placement near a reliable water tile, see the [B42 base locations guide](/guides/project-zomboid/b42-base-locations/); the [B42 new towns guide](/guides/project-zomboid/b42-new-towns/) and [forge base guide](/guides/project-zomboid/b42-forge-base/) cover the wider Build 42 map and crafting changes that sit alongside this system.

## Frequently asked questions

### How do you fish in Project Zomboid Build 42?

Equip a fishing rod and bait, enter combat stance next to water, and cast with the targeting cursor — ideally at ripples. Then manage the tension meter: mouse left reels in, mouse right gives slack, and you alternate while the fish tugs.

### What bait should I use in B42?

Insects such as worms are common and consumed every cast; Fishing Tackle is reusable with durability and a better fish-to-trash chance, best saved for a mid-range Fishing skill; Little Bait Fish only catches pike and brings more junk. Maggots and fish fillets are the easiest to stockpile.

### What is the best time to fish in B42?

The English documentation names dusk (18:00–21:00) and dawn (04:00–07:00) as a buff, rain as faster bites, and fog or wind as slower bites. No seasonal percentage is published in the English sources we verified.

### Why does my fishing line keep snapping?

Tension is too high. The wiki says to slacken with mouse right when the fish tugs, then reel again once tension drops; otherwise the line degrades or snaps.

### Why am I only catching trash?

Check that bait is selected — without it, only trash is obtained — and check the near-shore and distance penalties, which affect fish size and bite time. Trash has almost no line tension, so the meter tells you what you hooked.

### Does the Fishing skill matter?

Yes. The occupation and trait tables give starting Fishing levels, and the wiki says skill books make the skill quick to level even from zero; the game-file tables apply hook, population and bait multipliers on top.

## Related guides

- [Project Zomboid B42 Traits: Full List & Best Picks](/guides/project-zomboid/pz-b42-traits/)
- [Project Zomboid B42 Base Locations](/guides/project-zomboid/b42-base-locations/)
- [Project Zomboid B42 New Towns](/guides/project-zomboid/b42-new-towns/)
- [Project Zomboid B42 Forge Base](/guides/project-zomboid/b42-forge-base/)
- [Project Zomboid Hub](/games/project-zomboid/)

## Sources and verification note

Checked 28 December 2026 against PZwiki's English Fishing article (page version 42.18.0, updated 14 November 2026), including its Mechanics, Tips, Items and Fish sections and the cited developer comments in `fishing_properties.lua`; PZwiki's Build 42 feature list for the official "Fishing overhaul" description; and PZwiki's current stable build listing (42.22.2, 9 November 2026). The wiki carries explicit improve notices about the current minigame and the fish list being out of date for Build 42, so no species-by-species catch table or seasonal percentage is asserted. Community-language guides with numeric season tables were excluded as unverified English sources. Hotfixes can change these values; verify against your current build.

## Image credits

Cover: official Steam storefront background for Project Zomboid (The Indie Stone), a dark blue isometric scene with faint buildings, fences and figures. In-article image: an official Project Zomboid Steam storefront screenshot of a snowy riverside house and wooden pier, checked by eye on `sheet1228_final.jpg`; the same source screenshot is used by our [B42 base locations guide](/guides/project-zomboid/b42-base-locations/). It illustrates the water-tile environment only, not a fishing rod, bait or the minigame interface. Official game art via Steam; all rights to their respective owners.
