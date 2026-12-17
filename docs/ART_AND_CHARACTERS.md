# Art Direction & Characters (v0.1 draft)

## 1. Look and feel

- **"HD pixel" style.** Pixel art, but not crunchy retro. Chunky, rounded,
  blocky shapes with clean pixel edges, plus soft lighting, glows and smooth
  gradients layered on top. Think cozy toy diorama.
- **Camera:** 3/4 top-down (you see the top and the front of things). It is
  much easier to draw and animate than true isometric and works well for walking.
- **Mood:** warm, carefree, sky-and-clouds. Daylight on islands, soft blue
  mist in the Fog, glowing lanterns at dusk.
- **Original.** Inspired by the warmth of classic mobile base-builders, but every
  character, building and gift is our own design. Gifts must not resemble
  Telegram's gifts.

## 2. Technical art spec

| Item | Spec |
|---|---|
| Tile size | 32×32 px (rendered at 2× or 3× on phones) |
| Characters | 32×32 frame; body about 20 px tall; big head, block body |
| Buildings | Multiples of the tile: 2×2, 3×3, 4×4 tiles |
| Palette | One shared palette (~48 colours) so everything matches |
| Directions | Down, up, side (side is mirrored for left/right) |
| Tools | Aseprite (sprites and animation), Tiled (maps) |
| Lighting | Done in the engine (glow and light radius), not baked into sprites |

## 3. Player avatar (modular "paper doll")

Each avatar is assembled from layers, so a few drawings give thousands of combinations:

1. **Body** (4–6 skin tones)
2. **Face** (eyes and expressions)
3. **Hair** (8–12 styles × colours)
4. **Outfit** (starter set + cosmetics)
5. **Hat / head item** (cosmetic, seasonal)
6. **Held item** (a gift being carried, a shovel, a lantern)

**Animations (per direction):**

| Animation | Frames | Used for |
|---|---|---|
| Idle | 2–4 | Standing |
| Walk | 6 | Moving |
| Give | 4 | Handing a gift across |
| Dig | 4 | Ruins, Comet |
| Water | 4 | Garden care |
| Sit | 1–2 | Harbor benches |
| Emotes: wave, cheer, heart, laugh | 3–4 each | Social |

## 4. Crew

Small, simpler sprites than the avatar (about 16 px tall), each readable by silhouette:

| Crew | Silhouette idea |
|---|---|
| Scout | Light, with a feather or goggles; quick hop walk |
| Digger | Round, with a shovel and helmet lamp |
| Carrier | Big backpack |
| Lampbearer | Lantern on a pole; glows in the dark |
| Warden | Shield; stands by the lamp posts |

## 5. NPCs

| NPC | Where | Job |
|---|---|---|
| Harbor Keeper | Harbor | Tutorial, notice board |
| Old Lamplighter | Harbor at dusk | Hints at secrets (never says them outright) |
| Fog Trader | Edge of the Fog | Swaps Relics for Sap and Glow |

## 6. Buildings (first set)

Hearth, Garden plot, Grove, Lamp post, Workshop, Crew Hut, Dock, Bridge Post,
Storage. Each needs 3 upgrade looks (levels 1–3 to start), plus "overgrown"
and "dim" states for neglected islands.

## 7. Gifts (first set)

| Family | Examples to design |
|---|---|
| Lanterns | Moonlamp, Paper Fox Lantern, Star Jar |
| Blooms | Cloud Tulip, Glass Fern, Sleepy Mushroom |
| Critters | Puffling, Lamp Moth, Pebble Turtle |
| Relics (Fog) | Cracked Compass, Old Bell, Sky Map Fragment |

Each gift needs: an icon, an on-island sprite (with a small idle animation if
possible), and a "burnt-out" version.

## 8. Asset priority

1. Avatar base + walk/idle + 1 outfit (needed to test the Harbor)
2. Harbor tiles + a few props (benches, notice board, lamps)
3. Island tiles + Hearth + Garden + 1 gift
4. Give animation + gift-carrying sprite
5. Everything else per roadmap phase

For the prototype we can use placeholder art (or a licensed asset pack) and
replace it once the style is locked.
