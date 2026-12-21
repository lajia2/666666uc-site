---
title: "Abiotic Factor Base Power: Batteries at Night Explained"
description: "How Abiotic Factor batteries actually work at night: charge rates, the 270-second night, the 20-second gap on a single Makeshift Battery, and the ratios that cover it."
date: 2026-12-21
draft: false
games: ["Abiotic Factor"]
categories: ["Guides"]
tags: ["Base Building", "Power", "Batteries", "Night"]
author: "666666UC"
cover: /images/covers/abiotic-base-power.webp
coverAlt: "Abiotic Factor industrial facility interior with lit corridors"
imageCredit: "Screenshot via Steam storefront (Abiotic Factor, Deep Field Games)"
lastVerified: 2026-12-21
platform: "PC"
version: "current build"
---

**A single Makeshift Battery powering one device runs out 20 seconds before the power comes back on at night.** That is the real mechanic behind "abiotic factor battery runtime" searches — and the reason the "one battery per outlet" advice is only half-right. Here is the arithmetic, from the official community wiki.

{{< figure src="/images/screenshots/abiotic-base-power/1.webp" alt="Abiotic Factor industrial corridor with overhead lighting" caption="Night power cuts are a facility-wide event — batteries bridge the gap for the devices you choose." >}}

## The core numbers

From the Abiotic Factor Wiki (wiki.gg) Mechanics and Battery pages:

| Value | Number |
|---|---|
| Night length (default settings) | 270 seconds |
| Charge rate | 1 charge per 5 seconds |
| Drain rate | 1 charge per 5 seconds, per device |
| Makeshift Battery capacity | 50 charge → 250 seconds for one device |
| The gap | 270 − 250 = **20 seconds** without power |

That last row is the whole problem. A fully charged Makeshift Battery on a single device lasts 250 seconds; the night is 270. For 20 seconds, your fridge or crafting bench loses power.

## Why "one battery per outlet" is not quite enough

The wiki is explicit: on default settings, a single Makeshift Battery powering a single device **will lose power for 20 seconds at the end of the night**. To cover a critical device such as a Crafting Bench or Refrigerator, you need one of:

- **Two Makeshift Batteries in series** for one device (375 seconds — inefficient but enough), or
- **One Industrial Battery** (100 charge) for one device, or
- **One Industrial Battery for two devices** — which recreates the same 20-second gap, so watch the device count.

So "one battery per outlet" works only if the battery is big enough for everything downstream of it.

## The efficient ratios

Wiring batteries in series loses efficiency, so piling them up is not the answer. The wiki gives the ratios that actually cover the 270-second night:

| Setup | Runtime | Covers the night? |
|---|---|---|
| 3 Makeshift in series → 2 devices | 270.83s | Just enough |
| 2 Industrial in series → 3 devices | 291.67s | Yes |
| 1 Carbon (350 charge) → up to 6 devices | 270s+ | Yes |
| 2 Quantum in series → 25 devices | 274.62s | Yes |

The recommended pattern is **multiple parallel circuits**, each with 3 Makeshift Batteries feeding 2 devices, rather than one long series chain. An alternative from the wiki: one "root" battery near the socket feeding plug strips, each strip feeding its own battery on one device — the root battery exists only to cover that final 20 seconds.

{{< figure src="/images/screenshots/abiotic-base-power/2.webp" alt="Abiotic Factor facility room with workbenches and electrical equipment" caption="Split circuits by consequence: cold storage, chargers and defenses should not share one line." >}}

## "abiotic factor power outlets night" — what actually cuts out

Wall outlets stop providing power during the nightly facility blackout. Batteries charge from outlets while the power is on, then feed whatever is wired to them when it is off. A powered Crafting Bench also suppresses ordinary enemy respawns (though it does not stop Assault Events), which is why keeping it live overnight matters.

## A settings trick

The wiki notes that battery discharge is independent of the day/night cycle speed. Setting the cycle speed to about **1.1** removes the 20-second gap entirely without noticeably changing day length — because it makes the battery-to-device ratio an even integer. On standard settings, use the ratios in the table instead.

## What is not certain

Numbers are for **default settings** and the build current when this was checked. Custom world settings change night length and therefore the required ratios. Recipe costs for the batteries themselves are not listed here; check the in-game crafting menu.

## FAQs

### Why does my base lose power for 20 seconds at night?

A single Makeshift Battery lasts 250 seconds on one device, but the default night is 270 seconds. The 20-second gap is the shortfall.

### How do I cover the 20-second gap?

Use two Makeshift Batteries in series, one Industrial Battery, or a parallel circuit of 3 Makeshift feeding 2 devices (270.83s).

### Do batteries lose power if wired in series?

Yes, series wiring loses efficiency. Three Makeshift in series feeding two devices is the efficient sweet spot; more than three in series gets worse.

### Does a powered crafting bench stop all raids?

No. It suppresses ordinary enemy respawns, but it does not prevent Assault Events.

## Related guides

- [Abiotic Factor Leyak: Stop It With X-Ray Tower or Lamp](/guides/abiotic-factor/leyak-stop/)
- [Abiotic Factor Rare Resources: Steel Cable & Military Electronics Locations](/guides/abiotic-factor/rare-resources/)
- [Abiotic Factor Guides Hub](/games/abiotic-factor/)

## Sources and verification note

Checked 2026-12-21 against the Abiotic Factor Wiki on wiki.gg (Battery (Makeshift) and Mechanics pages) and the official Steam listing (app 427410). Charge/drain rates, the 270-second night, the 20-second gap and the series ratios are drawn directly from the wiki. All figures are for default settings and noted as build-dependent.

## Image credits

- Cover and in-article screenshots: Steam storefront, Abiotic Factor (Deep Field Games). Official game screenshots; all rights to their respective owners.
