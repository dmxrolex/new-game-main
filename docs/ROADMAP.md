# Roadmap (v0.1 draft)

The rule from the concept notes still holds: **test the most important question
first, and add nothing to a phase until the previous one has been tested.**
The most important question is: *do people want to come back?*

Each phase has an **exit check**. We don't start the next phase until it passes.

---

## Tech stack (serverless to start)

| Part | Choice | Why |
|---|---|---|
| Client | Telegram Mini App: Vite + TypeScript + **Phaser 3** | Mature 2D engine; tilemaps, sprites, lighting |
| Maps | Tiled → JSON | Phaser loads it directly |
| Backend | **Supabase**: Postgres, Realtime, Edge Functions | No server to run; free tier fits a 50-player test |
| Auth | Telegram `initData` checked in an Edge Function | Real Telegram sign-in, no passwords |
| Bot | grammY on an Edge Function webhook | Notifications, share links, inline gifts |
| Hosting | Cloudflare Pages or Vercel (static client) | Free, fast |
| Payments (later) | Telegram Stars | Required for digital goods |

Realtime walking in the Harbor uses Supabase Realtime (Broadcast + Presence),
with about 50 players per Harbor instance. If we outgrow it, we move the Harbor
to a dedicated realtime server (e.g. Colyseus). The rest stays serverless.

**Server is the source of truth** for gifts, timers, resources and raid
results. The client only displays them.

---

## Phase 0: Foundations (prototype)
*Goal: a character walks on a map inside Telegram.*

- [ ] Project setup: Vite + TS + Phaser, lint, deploy pipeline
- [ ] Opens inside Telegram as a Mini App (fullscreen, safe areas, haptics)
- [ ] Placeholder blocky avatar walking in 4 directions on a test tilemap
- [ ] Touch controls (tap-to-move) + camera follow
- [ ] Art-style test: one avatar + one tile set in the target style

**Exit check:** it runs smoothly (60 fps) on a mid-range Android phone inside Telegram.

## Phase 1: Social MVP (the retention test)
*Goal: answer "do people come back?" with 30–50 invited players over two weeks.*

- [ ] Telegram sign-in + permanent made-up nickname + avatar creator (basic)
- [ ] **Harbor**: shared plaza, live walking, chat bubbles, global chat log
- [ ] Chat safety: rate limit, report, ban, moderator tools
- [ ] Clans: create, request to join, clan chat
- [ ] **Own island** with a Hearth and one Garden that grows **one gift type**
- [ ] **Give a gift** inside the clan (walk across, hand over), with burn-out timer
- [ ] Profile with honest counters (given / received)
- [ ] Bot: "gift is ripe", "gift burns soon", "you received a gift"
- [ ] **Gift-as-invite** share link (friend's first gift waits for them)
- [ ] Basic analytics: D1 / D7 return, gifts given per player, chat messages

**Exit check:** players come back the next day and a week later in numbers worth
building on. (We agree the target numbers before the test starts.)

## Phase 2: The base-builder
- [ ] Building system: place, move, upgrade on the island grid
- [ ] Resources: Sap and Glow; Groves and Lamp posts
- [ ] Workshop + build timers
- [ ] More gift types and families; placed gifts give island effects
- [ ] First **hidden combos**
- [ ] Island upkeep (overgrown/dim states)
- [ ] Clan archipelago: bridges between members' islands

**Exit check:** players build and come back for timers without being reminded every time.

## Phase 3: The Fog & Crew
- [ ] Crew Hut + crew types (Scout, Digger, Carrier first)
- [ ] Island drift for inactive players → ruins in the Fog
- [ ] Fog expeditions (send crew, or walk your character with a light radius)
- [ ] Relics + Fog Trader
- [ ] Alt accounts as outpost islands (with limits on automation)

## Phase 4: Heists (raids)
- [ ] Lamps as defense; Lampbearer and Warden crew
- [ ] Async raids on island snapshots, server-validated
- [ ] Only ripe, ungiven gifts can be stolen; newcomer protection
- [ ] Replays + "revenge" visit
- [ ] Clan link to Telegram group (bot posts raid and clan news)

## Phase 5: Comet Night & Seasons
- [ ] Weekly live Comet event in the Fog (realtime digging, clan race)
- [ ] League with stages and season-end badges
- [ ] Seasonal gift line (the only permanent items)
- [ ] Clan levels and clan plaza upgrades

## Phase 6: Launch readiness
- [ ] Stars shop (**cosmetics only**); legal review before payments go live
- [ ] Moderation team + tooling, anti-bot measures
- [ ] Performance + load testing; Harbor sharding
- [ ] Onboarding polish, localisation (English, Hindi, Russian, …)
- [ ] Soft launch → public launch

---

## What we need decided before Phase 1

1. Final name (or keep "Cloudhold" as a working title).
2. Art source for the prototype: artist or asset pack.
3. Who owns what: code, art, community/moderation.
4. Retention targets for the Phase 1 test.
