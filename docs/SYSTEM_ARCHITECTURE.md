# System Architecture Analysis

This document provides a detailed analysis of the Ivy Valentine character's system architecture, including fight mode mechanics, skills, animations, and counter-party interactions.

---

## 1. File Structure Overview

| File | Purpose |
|------|---------|
| `ivy.def` | Character definition; links all CNS, CMD, SFF, AIR, SND files |
| `System.cns` | Main state machine: data, size, velocity, movement, intro/outro, guard, parry, throws, hit states |
| `Normal.cns` | Normal attacks (standing, crouching, jumping), throws, Zero Counter |
| `Specials.cns` | Special moves (Blade Extend, Snake Slash, Whip Slash, Spin Slash, Sky Strike, Arc Strike, Rising Blade) |
| `Supers.cns` | Super moves (Snake Bite, Tornado Slash, Shred Apart, Chaos Punishment) |
| `Helpers.cns` | Helper states: Parry detection, MAX Mode bar, Super Shield projectile, hit sparks, dust effects, Super Pause FX |
| `Command.cmd` | Command definitions for all moves and AI logic |
| `common1.cns` | Shared stcommon (referenced in def; typically in chars folder) |
| `Animation.air` | Animation definitions with collision boxes |
| `Sprite.sff` | Sprite graphics |
| `Sound.snd` | Sound effects |

---

## 2. Fight Mode Architecture

### 2.1 Power System

- **Power gauge:** 3000 max (default)
- **var(20):** MAX Mode timer (1000 ticks when activated; drains over time)
- **var(24):** Power level stored at MAX activation
- **Power Charge:** State 730 — Hold B+Y to charge power (state 730)
- **MAX Mode:** State 770 — C+Z with 1000+ power; grants 10% attack boost, 12.5% damage reduction

### 2.2 Movement States (System.cns)

| State | Type | Description |
|-------|------|-------------|
| 0 | Stand | Idle |
| 10–12 | Crouch | Stand→Crouch→Stand transition |
| 20–21 | Walk | Forward/back |
| 40–52 | Jump | Jump startup, air, landing |
| 100–111 | Run | Run forward, run stop, hop forward |
| 105–106 | Hop Back | Back dash, landing |
| 110–111 | Hop Forward | Forward dash |
| 120–155 | Guard | Standing, crouching, air guard, guard hit |
| 700–715 | Dodge/Roll | Evade, roll forward, roll backward |
| 730–731 | Power Charge | Charging power |
| 750 | Zero Counter | Parry counter (412p/412k) |
| 760–763 | Parry | Standing, crouching, jumping parry |

### 2.3 State Type Mapping

- **S** (Stand): Standing
- **C** (Crouch): Crouching
- **A** (Air): Airborne
- **L** (Liedown): Knocked down
- **U** (Unused): Inherits previous
- **H** (Hit): Being hit

### 2.4 Physics

- **N** (None): No gravity (during specials/supers)
- **S** (Stand): Ground physics
- **C** (Crouch): Crouch physics
- **A** (Air): Air physics

### 2.5 Variable Usage

| Variable | Purpose |
|----------|---------|
| var(3) | Jump type (1=low, 2=long low, 3=high) |
| var(5) | Special cancel flag |
| var(6) | Super cancel flag |
| var(7) | MAX cancel flag |
| var(9) | Counter hit flag (airborne opponent) |
| var(10) | Button variant (0=x/a, 1=y/b, 2=z/c) |
| var(13) | Hit count |
| var(15) | Juggle count |
| var(16) | Juggle flag |
| var(17) | UnGuardable duration |
| var(19) | Throw escape window |
| var(20) | MAX Mode timer |
| var(21) | Super cancel flash |
| var(22) | Hyper cancel flash |
| var(23) | Last super used (for Super Finish) |
| var(24) | Power at MAX activation |
| var(25) | EX move flash duration |
| var(26) | No-walk after parry |
| var(33)–var(36) | Hit spark positioning |
| var(38) | Throws disallowed flag |
| var(39) | Chaos Punishment projectile active |
| var(40) | Defense level (1=EX, 2=MAX) |

---

## 3. Skill Architecture

### 3.1 Normal Attacks (Normal.cns)

| Statedef | Move | Input | Anim | Notes |
|----------|------|-------|------|-------|
| 200 | Standing Light Punch | x | 200 | attr S,NA |
| 210 | Standing Medium Punch | y | 210 | Chain from 200 |
| 220 | Standing Strong Punch | z | 220 | Chain from 210 |
| 230 | Standing Light Kick | a | 230 | attr S,NA |
| 240 | Standing Medium Kick | b | 240 | Chain from 230 |
| 250 | Standing Strong Kick | c | 250 | Chain from 240 |
| 400–450 | Crouching | D+x/y/z/a/b/c | 400–450 | Low attacks |
| 600–650 | Jumping | (air) x/y/z/a/b/c | 600–650 | Aerial normals |
| 221 | Dodge Punch | During Dodge + x/y/z | 220 | Counter from dodge |
| 222 | Z-Counter Punch | From Zero Counter (412p) | 220 | Unblockable, invincible |
| 451 | Z-Counter Kick | From Zero Counter (412k) | 450 | Unblockable, invincible |

### 3.2 Special Moves (Specials.cns)

| Move | Input | Statedef | Anim | Description |
|------|-------|----------|------|-------------|
| Blade Extend | D,DF,F + x/y/z | 1000 | 1000 | Forward sword thrust; EX: x+y/y+z/x+z |
| Blade Extend EX | D,DF,F + (x+y)/(y+z)/(x+z) | 1001 | 1000 | Enhanced version, 500 power cost |
| Snake Slash | D,DF,F + a/b/c | 1010 | 1010 | Low whip sweep; EX variant |
| Snake Slash EX | D,DF,F + (a+b)/(b+c)/(a+c) | 1011 | 1010 | Enhanced, 500 power |
| Whip Slash | B,D,DB + x/y/z | 1020 | 1020 | Whip strike; two-hit (elem 6, 13) |
| Whip Slash EX | B,D,DB + (x+y)/(y+z)/(x+z) | 1021 | 1020 | Wall bounce on hit (→ 1131) |
| Spin Slash | D,DB,B + x/y/z | 1030 | 1030 | Spinning advance; projectile resist |
| Spin Slash EX | D,DB,B + (x+y)/(y+z)/(x+z) | 1031 | 1030 | Faster, 500 power |
| Sky Strike | F,D,DF + x/y/z | 1040 | 1040 | Overhead whip |
| Sky Strike EX | F,D,DF + (x+y)/(y+z)/(x+z) | 1041 | 1040 | Forward dash, projectile resist |
| Arc Strike | D,DB,B + a/b/c | 1050 | 1050 | Arcing whip (hitflag MAFD) |
| Arc Strike EX | D,DB,B + (a+b)/(b+c)/(a+c) | 1051 | 1050 | 500 power |
| Rising Blade | F,D,DF + a/b/c | 1060 | 1060 | Anti-air uppercut |
| Rising Blade EX | F,D,DF + (a+b)/(b+c)/(a+c) | 1061 | 1060 | 500 power |

### 3.3 Super Moves (Supers.cns)

| Move | Input | Statedef | Power Cost | Description |
|------|-------|----------|------------|-------------|
| Snake Bite | D,DF,F,D,DF,F + x/y/z | 3000 | 1000 | 5-hit rush; wall bounce |
| Snake Bite Max | D,DF,F,D,DF,F + (x+y)/(y+z)/(x+z) | 3005 | 2000 | Enhanced, more hits |
| Tornado Slash | D,DB,B,D,DB,B + x/y/z | 3020 | 1000 | Spinning multi-hit |
| Tornado Slash Max | D,DB,B,D,DB,B + (x+y)/(y+z)/(x+z) | 3025 | 2000 | Enhanced |
| Shred Apart | D,DF,F,D,DF,F + a/b/c | 3040 | 1000 | Three-stage whip combo |
| Shred Apart Max | D,DF,F,D,DF,F + (a+b)/(b+c)/(a+c) | 3045 | 2000 | Enhanced |
| Chaos Punishment | D,DB,B,D,DB,B + (a+b)/(b+c)/(a+c) | 3200 | 3000 | Level 3; projectile (Helper 3010) |

### 3.4 Throws (Normal.cns)

| Move | Input | Statedef | Notes |
|------|-------|----------|-------|
| Throw PP | F/B + x+y (or y+z, x+z) | 800→805/810 | Forward/back determines side switch |
| Throw KK | F/B + a+b (or a+c, b+c) | 900→905/910 | Multi-hit throw |
| Throw Escape | b/c/y/z during throw | 890 | 7-frame window (var 19) |

### 3.5 Zero Counter (System.cns, Normal.cns)

| Input | Statedef | Result |
|-------|----------|--------|
| 412p (B,DB,D + x/y/z) | 750 → 222 | Standing invincible punch |
| 412k (B,DB,D + a/b/c) | 750 → 451 | Crouching invincible kick |

Requires: 1000 power, not in MAX, during blockstun (150/152).

### 3.6 Parry System (System.cns, Helpers.cns)

- **Helper 765:** Parry detection; binds to root, checks fwd/down
- **Standing Parry:** State 760 — vs standing/jump attacks
- **Crouching Parry:** State 761 — vs crouching attacks
- **Air Parry:** State 762 — vs air attacks
- **Projectile Parry:** HitOverride for S/C/SC projectiles → 760/761/762

---

## 4. Animation & Counter-Party Mapping

### 4.1 Hit Reaction States (Counter-Party)

When Ivy hits the opponent, the target enters standard MUGEN hit states:

| Ivy Move | Target State | Anim Type | Notes |
|----------|--------------|-----------|-------|
| Normals | 5000/5010 | Light/Medium/Hard | Standard hit |
| Specials | 5000/5010 | Hard | Most use fall.recover |
| Whip Slash EX | 1131→1132→1133→1134 | Wall bounce | Target flies to wall, bounces |
| Snake Bite / Tornado Slash | 1131→1132→1133→1134 | Wall bounce | Same wall-slam chain |
| Chaos Punishment | 5000/5010 | Multi-hit | Projectile (3010) applies hits |
| Throws | 820/821 or 920/921 | Throw | Bind, damage, launch |

### 4.2 Wall Bounce Chain (States 1131–1134)

1. **1131:** Being launched (anim 5002)
2. **1132:** Heading toward wall (HitVelSet, gravity)
3. **1133:** Impact (PosSet at -160*Facing, anim 5010)
4. **1134:** Bounce back (VelSet -2.5,-8.5, anim 5051/5061)

### 4.3 Explod/Helper Animation IDs

| ID | Purpose |
|----|---------|
| 221, 421, 621 | Strong punch/kick FX (remove on state 0) |
| 1005, 1015, 1025, 1026, 1035, 1036, 1045, 1055, 1065 | Special move FX |
| 3001–3003, 3021–3023, 3041–3043, 3101–3103, etc. | Super move FX |
| 8100–8105 | Jump/dash dust |
| 8102 | Landing dust |
| 8110, 8111, 8120, 8121 | Impact dust |
| 8200 | Recovery FX |
| 8290 | "Counter!" text |
| 8291 | "Power Up!" (MAX Mode) |
| 8330, 8331 | Power charge aura/particles |
| 8350, 8351 | Zero Counter FX |
| 8500–8502, 8510–8512, 8520–8522 | Super Pause FX |
| 8600–8615 | Super Finish text |

### 4.4 Hit Spark Helpers (Helpers.cns)

| Statedef | Use |
|----------|-----|
| 8000 | Guard spark (normal) |
| 8001 | Guard spark (special) |
| 8010–8014 | Hit sparks (weak/medium/strong/special/super) |
| 8020–8024 | Slash spark (center, streaks, back, impact, particles) |

---

## 5. AI Architecture (Command.cmd)

AI logic is embedded in `[State -1]` controllers within Command.cmd:

- **Super usage:** Chaos Punishment, Shred Apart Max, Tornado Slash Max, Snake Bite Max
- **Special usage:** All specials with distance/state checks
- **Zero Counter:** When blocking, low life, close range
- **Throws:** PP and KK with proximity
- **Normals:** Chain from light to strong based on distance
- **Movement:** Run forward, hop back, dodge, guard, power charge
- **Random factors:** `AILevel ** 2 / 64.0` scales decision probability

---

## 6. Helper Architecture (Helpers.cns)

| Statedef | Purpose |
|----------|---------|
| 765 | Parry detection (ReversalDef for S/C/SC) |
| 766 | Parry success (destroy) |
| 780 | MAX Mode bar (Explod 780–782) |
| 3010 | Chaos Punishment projectile (Super Shield) |
| 3015–3016 | Projectile fade/cleanup |
| 8000–8024 | Hit/guard sparks |
| 8100 | Jump dust |
| 8103 | Dash dust |
| 8110–8111 | Impact dust |
| 8200 | Recovery FX |
| 8290 | Counter FX |
| 8291 | MAX Mode "Power Up!" |
| 8330–8331 | Power charge aura/particles |
| 8350 | Zero Counter FX |
| 8500, 8510, 8520 | Super Pause FX (Level 1/2/3) |
| 8600 | Super Finish (move name display) |
| 8999 | Camera control (Turns intro) |

---

## 7. Common State Overrides

The character uses `stcommon = common1.cns` for shared states. System.cns overrides:

- **5100–5110:** Hit ground, liedown
- **5200–5210:** Fall recovery (ground/air)
- **5025:** Forced P2 recovery
- **5205:** Target safe fall
- **5035:** Air hit transition
- **5500:** Continue screen
- **5950:** Cheap KO
- **6900–6901:** Turns intro

---

## 8. Victory Quotes (System.cns [Data])

- "My old life is dead to me."
- "There's no room for fear in my soul!"
- "For better or worse...this sword is my fate."
- "Curse the ill fortune that led you to me."
- "Come now... I need a bit more fun than that."
