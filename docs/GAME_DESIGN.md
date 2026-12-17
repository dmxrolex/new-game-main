# Cloudhold — Game Design (v0.1 draft)

> **Working title.** "Cloudhold" is a placeholder until we pick a final name.
> This is a draft built from the original concept notes. Every number here is a
> guess to be tested with real players, not a decision.

## 1. The game in one paragraph

A cozy clan base-builder that lives inside Telegram. Every player owns a small
**floating island** in the sky and a cute, blocky, slightly pixelated character
who walks around it. Islands grow **gifts**: rare, beautiful items that you
**cannot keep for yourself**, only give to clanmates. Clan islands are joined by
bridges into one archipelago. Islands of players who stop coming back drift into
the **Fog**, where others explore and loot them. Once a week a **Comet** falls
into the Fog and clans race live to dig it out. Money never buys gifts: time and
people create the value.

## 2. Pillars

Every feature has to serve at least one of these. If it serves none, it does not go in.

| Pillar | What it means in the game |
|---|---|
| **Belonging** | Your island is physically bridged to your clan's islands. Gifts move only inside a clan. |
| **Being noticed** | Your island, avatar and gift shelf are public. Every gift on display shows who gave it. |
| **Looking forward to something** | Gifts ripen slowly; the Comet falls on a fixed weekly schedule; seasons end. |
| **Being needed** | Newcomers can't grow good gifts yet; veterans give to them. Clans need diggers on Comet night. |
| **Knowing a secret** | Hidden gift combos and imbalances the game never explains. Players find them and share them. |
| **Not feeling poor** | Money buys only cosmetics. Gifts, power and rank come from time and people. |

## 3. What makes it unique on Telegram

Most Telegram mini-games today are tap-to-earn clickers tied to tokens. We are
deliberately the opposite: a living social world with no token and no cash-out.

1. **Gift-as-invite (the viral loop).** A player can send a gift to someone
   *outside* the game through a share link or the bot's inline mode in any chat.
   The friend taps it, the game opens, and their **first beautiful gift is
   already waiting**, received rather than earned. Being invited feels like
   being given something, not like being spammed.
2. **Clans linked to real Telegram groups.** A clan can connect its Telegram
   group. The bot posts there: "Comet lands in 10 minutes", "Mira's island is
   drifting, someone visit her", "New member request". The clan lives where its
   people already talk.
3. **The bot brings people back.** "Your Moonlamp is ripe and burns out in 6
   hours. Who will you give it to?" Notifications are the retention engine, and
   Telegram delivers them for free.
4. **A world you walk in, not a menu you tap.** The Harbor is a shared plaza
   where everyone's character walks around and chat appears in speech bubbles
   above their heads. This is rare in Telegram mini apps.
5. **Generosity is the defense.** Ripe gifts that you *hoard* can be snatched
   by raiders; gifts you have *given* are safe on the receiver's shelf. The
   rules make hoarding risky and giving smart.
6. **Two-to-three-minute sessions.** Built for the way people open Telegram:
   check the island, give a gift, read the chat, leave. Long play is optional
   (Fog trips, Comet night).
7. **Secrets that spread through Telegram channels.** Undocumented gift combos
   are made to be discovered and posted in community channels.
8. **Several accounts is a legitimate play style.** An alt account can be an
   outpost island. It is the only way to "give yourself" a gift, and it costs
   real time to grow.

## 4. The world

- **Sky Islands.** Each player's base. Starts small (about 12×12 tiles) and
  grows with Hearth level. Grid-based building in a 3/4 top-down view.
- **The Harbor.** The central island and global hangout. Avatars walk, sit,
  emote and chat in bubbles. Notice boards hold clan recruitment posts. It is
  split into instances of about 50 players so it never feels empty or overcrowded.
- **Clan Archipelago.** Members' islands bridged around a shared clan plaza
  that grows with clan level.
- **The Fog.** The world's edge. Drifted islands (ruins), wild finds and the
  weekly Comet. You only see as far as your light reaches.

## 5. Core loops

### Session loop (2–3 minutes)
Open the game → collect what grew → water and care for the gardens →
**give a ripe gift** to a clanmate (your character walks across the bridge and
hands it over) → place a gift you received → read the Harbor chat → leave.

### Daily loop
Ripe gifts **burn out after about 3 days** if nobody gives them away, so you
come back to give. Build or upgrade one thing. Send crew on one Fog expedition.

### Weekly loop: Comet Night
At a fixed, announced hour a Comet falls somewhere in the Fog. Clans send
characters and crew, find it, and **dig together**: more diggers dig faster.
The first clan to break it open shares a seasonal gift. The last five minutes,
with two clans digging at the same spot, is the "clan war" moment.

### Season loop (about 6 weeks)
League placement, the season's exclusive gift line, and seasonal items, the
only things that **never** disappear. Season end resets the league.

### The whole thing in one line
**Grow → give → the gift powers its receiver's island → power lets you reach
deeper into the Fog → the Fog yields rare things → clans race for the Comet →
seasonal items stay forever.**

## 6. Mechanics

### 6.1 Gifts
- **Grown** in Gardens on your island. Ripening is slow (hours to days) and
  only partly predictable.
- **Cannot be kept by the grower.** Your own ripe gift must be given to a
  clanmate. Ungiven ripe gifts burn out after ~3 days.
- **Received gifts** go on your island or shelf and show the giver's name forever.
- **Gifts do something.** Each placed gift adds a property to the island:
  light radius, faster ripening, Fog sight, crew speed, defense.
- **Hidden combos.** Certain gifts placed next to each other produce
  undocumented effects or grow something rare. The game never lists them.
- **Families:** Lanterns (light), Blooms (plants), Critters (tiny pets that
  wander the island), Relics (found in the Fog). Rarity tiers, plus a seasonal line.
- **Honest numbers.** The profile shows small, real counters: gifts given,
  gifts received, Comets dug.
- **Original designs only.** Nothing should look like Telegram's own gifts.

### 6.2 Base building
- **Hearth** is the island's core; its level gates island size and building caps.
- **Gardens** grow gifts. **Groves** produce Sap. **Lamp posts** produce Glow and
  light the island. **Workshop** builds and upgrades. **Crew Hut** houses crew.
  **Dock** launches Fog expeditions. **Bridge Post** links to the clan.
- **Resources:** only two, **Sap** (building) and **Glow** (light, expeditions,
  defense). Gifts are items, not currency.
- **Upkeep:** an island left alone gets overgrown and dim, and eventually drifts.
  It is your face, so it needs care.

### 6.3 Crew
Small helper characters that work for you:

| Crew | Role |
|---|---|
| Scout | Fast; sees further through the Fog |
| Digger | Digs ruins and Comets |
| Carrier | Carries more loot home |
| Lampbearer | Carries light; counters darkness on raids |
| Warden | Guards your island at home |

### 6.4 Raids ("Heists")
- You send crew to another player's island. They try to snatch **ripe,
  ungiven** gifts and some resources.
- **Light vs shadow:** defenses are lamps. Crew in the dark are hidden; crew in
  lamplight get caught. Attacking means planning a path through the shadows.
- **Given gifts are never stolen.** Hoarding is what makes you a target.
- Raids are **asynchronous**: you raid a snapshot of the island, as in the
  genre, so nobody has to be online at the same time. The server checks every result.

### 6.5 Fog expeditions
- Islands whose owners stay away (~7+ days) drift outward and become **ruins**.
- Players send crew or walk their character into the Fog, find ruins and
  collect burnt-out gifts, Relics and resources.
- Results are roughly **half luck, half hidden balance** (light radius, crew
  mix, combos on your island).
- Coming back pulls your island back in, so drifting is never permanent loss of
  the island itself, only of what was left lying around.

### 6.6 Clans
- Entry by request. Clan chat in game, optionally linked to a Telegram group.
- Clan level grows with gifting inside the clan and Comet results. Higher
  levels unlock a bigger clan plaza, more bridge slots and shared decorations.
- Leaving a clan unhooks your bridge: your island visibly drifts away.

### 6.7 League
- Placement is driven by what you **collected and gave** each stage (Relics
  found, Comet digs, gifts given), not by raids alone, so generous players climb too.
- Season-end badges stay on the profile.

### 6.8 Newcomers
- The first gift comes from whoever invited you, or from a Harbor "greeter"
  veteran who gets a badge for welcoming people.
- The first 3 days are protected from raids.

## 7. Money

- Payments use **Telegram Stars** (required for digital goods in mini apps).
- Stars buy **cosmetics only**: avatar outfits, hats, island decorations,
  bridge styles, chat-bubble skins.
- **Never** sell gifts, gift seeds, random boxes or anything random for money.
- No token, no NFT and no cash-out at launch. Talk to a lawyer before any payments go live.

## 8. Safety

- Anonymous by default: other players see a nickname, never the Telegram profile.
- Global chat rate limits, reports, bans and moderators from day one.
- No private chats between strangers at the start.
- Limit **automation**, not people: test every mechanic against a player with
  a hundred accounts.

## 9. Still undecided

- [ ] Final name.
- [ ] How long until a ripe gift burns out (3 days?) and an island drifts (7 days?).
- [ ] Exact raid rules: how much can be taken, and how often.
- [ ] Comet time zone: one global time, or regional Comets?
- [ ] How many accounts per person, and how fast new ones unlock.
- [ ] Art: hire an artist, or start with an asset pack for the prototype.
- [ ] Who on the team owns what.
