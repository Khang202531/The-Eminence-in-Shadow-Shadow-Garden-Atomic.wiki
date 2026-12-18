# 🌑 The Eminence in Shadow: Shadow Garden & Atomic — Official English Wiki

<div align="center">
<img src="https://raw.githubusercontent.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/HEAD/docs/images/icon.png" alt="Shadow Garden Icon" width="130" />

**Welcome to the Official English Wiki for _The Eminence in Shadow: Shadow Garden & Atomic_ (`v1.1.6` — Forge 1.20.1 / NeoForge 1.21.1)!**

🌐 **Language / 言語切替**: **🇺🇸 English Wiki (Current)** ｜ **[🇯🇵 日本語 Wiki (Switch to Japanese)](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/Home-JA)**
</div>

---

## 📸 Visual Highlights

| 3D Shadow Coat & Mana HUD | "I am the All-Range Atomic." Chant & Magic Circle |
| :---: | :---: |
| ![99% Slime Suit & Shadow Morph](https://raw.githubusercontent.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/HEAD/docs/images/screenshot_2_slime_suit.png) | ![Atomic Chant & Magic Circle](https://raw.githubusercontent.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/HEAD/docs/images/screenshot_3_atomic_chant.png) |

---

## ✨ What's New in v1.1.6

> **Platform Compatibility**: `v1.1.6` shares one unified, regression-verified specification across **Minecraft Forge 1.20.1** and **Minecraft NeoForge 1.21.1**. Detailed numbers, formulas, and config defaults live in each dedicated chapter and the Master Specification.

- **PvP Balance & Competitive Preset (`pvp-competitive`)**: Added 15-tick PvP multi-hit damage/shield decay (`1.00 → 0.65 → 0.45 → 0.30`), PvP armor-pierce scaling (`pvpArmorPierceScale = 0.35`), strict Darkness/Slowness diminishing returns & immunity windows (`PvpDebuffPolicy`), Bleed (`1.35×` PvP cap) and Magic Inhibition (`0.55×` PvP heal floor) rebalancing, plus the 5th bundled **`pvp-competitive`** server preset.
- **Mana Economy Rebalance (1–3 Min PvP Pacing, `combatManaRegenMultiplier = 0.40`)**: Rebalanced base MP regeneration (`5.0 MP/s`), armor/weapon/rank pools (`1,000` base up to `2,400 MP` at Rank 8 + Full Suit + Atomic), conductivity amplification (`+25%` at 99%), Slime Shield (`20.0 MP/DMG`, `16.0` at Tier 2), Slime Guard (`10.0 MP/hit`), and a 6-second (`120t`) **in-combat regen multiplier (`0.40×`)** alongside `maxManaMultiplier`, removing `1 MP` light-skill spam across all weapons.
- **Per-Skill Individual Cooldowns, Unified 3-Charge Shadow Dash & Direct Cast Keys**: Replaced single-item cooldown locks with zero-allocation per-skill cooldowns (`SkillCooldownTracker`) + `8t` GCD and HUD cooldown timers, unified all players onto a shared ground/air **3-Charge Shadow Dash** (`3` diamond pips on HUD, `60t / 3.0s` recharge per charge, `22/C` capped `36 MP`, weapon/origin-exclusive dashes abolished), and added **6 unbound direct-cast & dedicated dash keybinds** (`shadow_dash`, `cast_skill_1..4`, `cast_ultimate`).
- **Anime Combat Choreography, 3D Combat VFX, Public API & Polish**: Added wrist-pivoted 1st-person & full-body 3rd-person animations across **14 weapon classes** (`enableCustomWeaponAnimations = true`), zero-allocation 3D spatial combat VFX (`CombatVfxRenderer`, `enableCombatVfxTrails = true`), automatic 2D resource-pack GUI bypass (`EminenceItemRenderer`), dependency-free integration API (`EminenceShadowApi`), dash camera-tilt fix (`enableCombatCameraTilt = false` default), auto-hidden `NoAI:1b` bossbars (`ShowBossBarWhenNoAI` NBT), Shadow Coat `4px` arm & Origin Z-fighting fixes, and one-time Origin starter weapon grants (`originStarterWeaponsClaimed` + `/mana origin grant_weapons`).

<details>
<summary>Previous Highlights (v1.1.5 & Earlier — All Included)</summary>

- **Dedicated Guard Key (`X`) & Uncluttered Controls**: Separated Slime Guard / Just-Guard Parry onto the dedicated **`X`** key (`guardUseShiftFallback = false` by default), fixed Full Mode in `SkillLoadoutScreen` (9 skills), required both hands empty to materialize the Jet-Black Sword, and rebuilt all 5 screens + 2 HUDs with `EminenceUiTheme` & `ManaHudLayout` down to GUI Scale 4.
- **Kagemasu 17-Archetype AI, Shadow Storage (`N`) & Configured Sparring**: Differentiated all 17 Kagemasu/Cult/Hero bosses into `RANGED_CASTER` / `COUNTER_GUARDIAN` / `MELEE_RUSHER`, plus persistent Shadow Storage squads (`N`), *Sparring Setup Screen* (`sparring_baton`), chargeable *I am Atomic.*, 16 Origins, 59 Common + 6 Client options, **5 server presets**, and 12 `/shadowbuild` structures.

</details>

---

## 🎯 Quick Route by Player Goal

- **New Players**: Check the in-game *Shadow Garden Chronicle* book + **[01. Getting Started, Controls & Progression](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/01-Getting-Started-and-Controls-EN)**
- **Combat & Build Crafters**: Dive into **[02. Mana & Suit](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/02-Mana-and-Slime-Bodysuit-EN)**, **[03. Combat & Parry](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/03-Combat-Parry-and-Status-Marks-EN)**, **[04. I am Atomic](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/04-I-Am-Atomic-EN)** & **[05. Weapons](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/05-Weapons-and-Artifacts-EN)**
- **Server Admins & Modpack Creators**: See **[08. Commands, Presets & Config](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/08-Commands-Config-and-Advancements-EN)** + **[Master Spec (`WIKI_SPECIFICATION.md`)](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/blob/main/WIKI_SPECIFICATION.md)** *(Full single-file lookup reference for Modpacks, KubeJS, FTB Quests & Datapacks — Ctrl+F & AI-ready)*

[Installation](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/01-Getting-Started-and-Controls-EN) | [Zenith Atomic](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/04-I-Am-Atomic-EN) | [Weapon Catalog](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/05-Weapons-and-Artifacts-EN) | [Boss & Ally Guide](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/06-Bosses-and-Companions-EN)

---

## 🧭 English Wiki Chapters

> 🇯🇵 日本語のWikiページ一覧は **[日本語 Wiki ホーム (`Home-JA.md`)](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/Home-JA)** をご覧ください。

| Chap. | English Page Link | Japanese Page Link | Experience & Topic Overview |
| :-: | :--- | :--- | :--- |
| **01** | **[Getting Started, Controls & Progression Guide](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/01-Getting-Started-and-Controls-EN)** | **[JA Chap. 01](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/01-Getting-Started-and-Controls)** | Installation, keybindings (Classic & Combat Hotbar modes), and a step-by-step survival progression route |
| **02** | **[Mana, Conductivity & Slime Bodysuit](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/02-Mana-and-Slime-Bodysuit-EN)** | **[JA Chap. 02](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/02-Mana-and-Slime-Bodysuit)** | Tiered Mana Conductivity, Mana Shield absorption, Overdrive compression, 3D Shadow Coat morph & Civilian Disguise (`V`) |
| **03** | **[Action Combat, Just-Guard Parry & 7 Marks](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/03-Combat-Parry-and-Status-Marks-EN)** | **[JA Chap. 03](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/03-Combat-Parry-and-Status-Marks)** | Slime Guard, Just-Guard Parry counters & projectile reflection, Posture Break windows, high-speed dashes & 7 Combat Marks |
| **04** | **[Ultimate Art: "I am Atomic." & All Modes](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/04-I-Am-Atomic-EN)** | **[JA Chap. 04](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/04-I-Am-Atomic)** | Hold Right-Click charging, 3 posture-branched forms (Sphere / Directional Beam / Sky Zenith Dome), and all 5 Atomic variants |
| **05** | **[Weapons, Artifacts & Gadgets Catalog](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/05-Weapons-and-Artifacts-EN)** | **[JA Chap. 05](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/05-Weapons-and-Artifacts)** | Complete stats, skills & cooldown reference for all Shadow, Seven Shadows, Hero/Cult weapons & Slime gear |
| **06** | **[Bosses, World Mobs & Covenant (Spoilers)](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/06-Bosses-and-Companions-EN)** | **[JA Chap. 06](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/06-Bosses-and-Companions)** | Full boss rosters, phase tactics, Shadow Rank progression, Possessed rescuing, Race Villages, Shadow Storage & Sparring |
| **07** | **[All Crafting Recipes Reference](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/07-Crafting-Recipes-EN)** | **[JA Chap. 07](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/07-Crafting-Recipes)** | Full crafting grids for Member/Slime Suits, weapons, tools, Chronicle, Shadow Seal, Sparring Baton & Boss Resonators |
| **08** | **[Advancements, Commands, Presets & Config](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/08-Commands-Config-and-Advancements-EN)** | **[JA Chap. 08](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/08-Commands-Config-and-Advancements)** | Advancement tree, `/mana` & `/shadowbuild`, 5 Server Presets comparison table, anti-grief rules & full config/architecture notes |
| **📄** | **[Single-File Master Spec (`WIKI_SPECIFICATION.md`)](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/blob/main/WIKI_SPECIFICATION.md)** | — | Combined bilingual master data reference for Modpack / KubeJS / FTB Quests / Datapack authors |

---

## 🔄 Core Gameplay Loop

```mermaid
flowchart LR
    Origin["1. Choose Origin<br/>& Craft Slime Gear"] --> Mana["2. Raise Conductivity<br/>& Suit Mastery"]
    Mana --> Combat["3. Guard, Just-Parry<br/>& Combat Marks"]
    Combat --> Bosses["4. Conquer Bosses,<br/>Recruit & Store Squad"]
    Bosses --> Atomic["5. Unleash Charged<br/>'I am Atomic.' Forms"]
    Atomic --> Bosses
```

---

## 📊 Mod Scope at a Glance

| Feature Area | Highlights | Where to Read More |
| :--- | :--- | :--- |
| **Playable Origins & Morph** | 16 Character Origins with custom traits, 3D Character Attire & glowing Slime Bodysuit (`V` disguise toggle) | [Chap. 01](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/01-Getting-Started-and-Controls-EN) · [Chap. 02](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/02-Mana-and-Slime-Bodysuit-EN) |
| **Arsenal & Gadgets** | Shadow/Cid gear, Seven Shadows signatures, Hero/Cult relics, *Shadow Summon Seal* & *Sparring Baton* | [Chap. 05](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/05-Weapons-and-Artifacts-EN) · [Chap. 07](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/07-Crafting-Recipes-EN) |
| **Action Combat & Atomics** | Timed Just-Guard Parries, Posture Breaks, Combat Hotbar mode (`R`), and 3-form chargeable *I am Atomic.* | [Chap. 03](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/03-Combat-Parry-and-Status-Marks-EN) · [Chap. 04](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/04-I-Am-Atomic-EN) |
| **World, Bosses & Allies** | Multi-phase 3D bosses, Demon Possessed curing, Race Villages, Covenant allies, Shadow Squads & configured Sparring | [Chap. 06](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/06-Bosses-and-Companions-EN) |
| **Multiplayer & Admin** | No required dependencies, 5 ready-to-use Server Presets, spawn/dimension protections & `/shadowbuild` | [Chap. 08](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/wiki/08-Commands-Config-and-Advancements-EN) · [Master Spec](https://github.com/Khang202531/The-Eminence-in-Shadow-Shadow-Garden-Atomic/blob/main/WIKI_SPECIFICATION.md) |
