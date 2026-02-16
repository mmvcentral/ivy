# Translation Reference

## Language Status

All CNS, CMD, and DEF files in the Ivy character folder are written in **English**. No Japanese or other non-English content was found in comment lines or code.

---

## Technical Terms Glossary

The following terms appear in CNS/CMD/DEF files and may be useful for reference:

| Term | Meaning |
|------|---------|
| **attr** | Hit attributes (S=Stand, C=Crouch, A=Air, NA=Normal Attack, SA=Special Attack, HA=Hyper Attack, NT=Normal Throw, etc.) |
| **hitflag** | Hit flags (M=Mid, A=Air, F=Fall, D=Down, etc.) |
| **guardflag** | Guard type (M=Mid, L=Low, H=High, A=All) |
| **AnimElem** | Animation element (frame) number |
| **Statedef** | State definition block |
| **HitDef** | Hit definition (damage, knockback, etc.) |
| **Explod** | Explosion/effect object |
| **Helper** | Helper entity (projectile, effect, etc.) |
| **VelSet** | Velocity set |
| **PosSet** | Position set |
| **CtrlSet** | Control set (player input enabled/disabled) |
| **NotHitBy** | Invincibility (value SCA = Stand, Crouch, Air) |
| **MoveType** | I=Idle, A=Attack, H=Hit |
| **StateType** | S=Stand, C=Crouch, A=Air, L=Liedown |
| **physics** | N=None, S=Stand, C=Crouch, A=Air |
| **poweradd** | Power gauge change |
| **sprpriority** | Sprite draw priority |
| **facep2** | Face opponent |
| **forcestand** | Force standing on hit |
| **fall.recover** | Allow air recovery |
| **envshake** | Screen shake |
| **palFX** | Palette effect (flash) |
| **sparkNo** | Hit spark animation ID |
| **412p / 412k** | Numpad notation for B,DB,D + punch/kick (Zero Counter) |

---

## Command Input Notation

| Symbol | Direction |
|--------|-----------|
| F | Forward |
| B | Back |
| D | Down |
| U | Up |
| DF | Down-Forward |
| DB | Down-Back |
| UF | Up-Forward |
| UB | Up-Back |
| x, y, z | Punch (Light, Medium, Strong) |
| a, b, c | Kick (Light, Medium, Strong) |
| ~ | Release (e.g., ~x = release x) |
| / | Hold (e.g., /$F = hold forward) |

---

## File-Specific Notes

- **Command.cmd:** All command names and comments are in English.
- **System.cns, Normal.cns, Specials.cns, Supers.cns, Helpers.cns:** Comments are minimal; section headers use English.
- **ivy.def:** Standard MUGEN def format; no translation needed.
- **Movelist.txt:** Move names and inputs are in English.

---

## Future Translations

If Japanese or other language content is added to the character in future versions, add entries to this file in the format:

```
| Original (Language) | English |
|--------------------|---------|
| 原文               | Translation |
```
