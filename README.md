# BG3-character-randomizer

# 🎲 Baldur's Gate 3 — Chaos Run & Multiclass Randomizer

A zero-decision, co-op-ready character and level-up randomizer built for **Baldur's Gate 3 (Patch 8)**. Designed for veteran players who have already mastered Honour Mode and want a genuinely unpredictable challenge run where every stat point, class level, subclass, feat, spell, and class sub-choice is dictated by fate.

---

## 🎯 Aim of the Randomizer

- **Eliminate Comfort Builds & Min-Maxing:** Prevents players from defaulting to familiar meta builds by forcing pure, unweighted random choices at character creation and on every single level-up.
- **Zero-Decision Level-Up Screen:** Automatically resolves not only your class and subclass, but every extra prompt inside BG3's level-up UI (feats, spells, cantrips, skill proficiencies, expertise, fighting styles, metamagic, eldritch invocations, maneuvers, etc.).
- **Built for Co-op & Act-by-Act Chaos:** Tracks a full 4-character party (Custom Co-op Players + BG3 Companions / Withers Hirelings) with structured safety valves and mandatory **End-of-Act Forced Respecs**.

---

## 📜 Challenge Run Guidelines

### 1. The 1x Emergency Saving Reroll (Per Act)
- Each party member is granted **one single Emergency Reroll token per Act** (`1x Emergency Reroll`).
- **How It Works:** If a level-up roll completely bricks your character (for example, rolling a 6th consecutive 1-level dip right before a major boss or getting an unplayable feat/class combo), you may spend your token to **undo and immediately re-roll your most recent level-up**.
- **Strict Limitation:** It can only be used on the level you *just* rolled (you cannot go back and rewrite earlier levels), and once spent, the token remains locked until the current Act is completed.

### 2. Mandatory End-of-Act Forced Reroll (Withers Respec)
- Completing **Act 1** and **Act 2** triggers a mandatory **Withers Forced Respec** for the entire party before entering the next Act (plus an optional **Act 3 Chaos Surge** respec).
- **How It Works:**
  1. Your finished Act build is archived into each character's collapsible **Past Act Builds** log.
  2. Your current total character level is preserved, and every player's **1x Emergency Reroll** token is refreshed for the new Act.
  3. All classes, subclasses, feats, spells, and sub-choices are wiped and **re-rolled from Level 1 up to your current level**.
  4. Visit Withers in camp and rebuild your characters in-game to match their new Act fate.
- **Reincarnation Option:** By default, your *Origin, Race, Background, and Base Stats* remain locked across Acts while only your build mutates—or you can uncheck **Keep Origin & Stats on Act Reroll** for a full reincarnation.

---

## ⚙️ Core Logic & Rules Engine

### 1. Pure Unweighted Randomization (`Math.random()`)
- Every roll in the app uses uniform random selection with **no class weighting, synergy bias, or pity protection**.
- All **12 official classes** have an equal `1-in-12` (`8.33%`) probability on every level-up (unless constrained by optional Chaos Rules like *Multiclass Cap* or *Unique Lv.1 Class*).

### 2. Legal 27-Point Buy Character Creation
- **Custom Characters Only:** Generates either **Custom (Tav)** (with a random Race/Subrace and any of the 11 standard Backgrounds) or **The Dark Urge** (locked to the *Haunted One* background).
- **Exact BG3 Point-Buy Math:** Starts every ability score at a baseline of **8** and randomly allocates all **27 points** one point at a time (`1 pt` per step from `8 → 13`, `2 pts` per step from `13 → 15`, capped at `15` base).
- **Bonus Allocation:** Randomly assigns **+2** and **+1** to two distinct stats, producing valid starting spreads between **8 and 17** that can be entered directly in-game without errors.

### 3. True BG3 Multiclassing & Patch 8 Subclass Locking
- Tracks individual class levels alongside total character level (`1–12`, or `1–20` when the **Unlock Level Curve Mod** toggle is active).
- Subclasses automatically roll and lock at the exact class level BG3 requires:
  - **Class Level 1:** Cleric, Paladin, Sorcerer, Warlock
  - **Class Level 2:** Druid, Wizard
  - **Class Level 3:** Barbarian, Bard, Fighter, Monk, Ranger, Rogue
- Includes all **48 official subclasses**, including all **12 Patch 8 additions** (*Path of the Giant, College of Glamour, Death Domain, Circle of Stars, Arcane Archer, Way of the Drunken Master, Oath of the Crown, Swarmkeeper, Swashbuckler, Shadow Magic, Hexblade, Bladesinging*).

### 4. Exact Feat & Sub-Choice Progression
- Triggers feats at class levels **4, 8, and 12** (plus **Fighter Lv.6** and **Rogue Lv.10**, and **16 / 19 / Fighter 14** when Level 20 Mod mode is enabled).
- Automatically rolls sub-choices for multi-option feats like *Ability Improvement* (`+2` or `+1/+1`), *Elemental Adept*, *Resilient*, *Tavern Brawler*, and *Athlete*.
- Prevents duplicate selections across feats, skill proficiencies, expertise, invocations, maneuvers, and spells.

### 5. Spellcasting, Prepared Loadouts & Class Picks
- **Known Casters** (*Bard, Sorcerer, Warlock, Ranger, Eldritch Knight, Arcane Trickster*) roll exact newly gained Cantrips, Spells Known, Mystic Arcanum, and Magical Secrets at each level.
- **Prepared Casters** (*Wizard, Cleric, Druid, Paladin*) roll Wizard Spellbook additions, always-prepared Domain/Oath/Circle spells, and a daily **Prepared Spell Loadout** (`Class Level + Casting Modifier`) with a **Long Rest Reroll** button.
- Automatically rolls class-specific choices such as **Skill Proficiencies** (deduplicating your Background skills), **Expertise**, **Fighting Styles**, **Eldritch Invocations & Pact Boons**, **Sorcerer Metamagic**, **Battle Master Maneuvers**, **Arcane Archer Shots**, and **Ranger/Druid/Barbarian** archetype picks.

### 6. Companion & Hireling Party Sync
- Recruited **BG3 Companions** and **Withers Hirelings** lock in their canonical Race and Background with randomized 27-Point Buy stats.
- With **Sync Companion Levels** enabled, recruited companions automatically level up alongside the main players and undergo the same mandatory End-of-Act Withers Forced Respec.

---

## 💾 Persistence & Portability

- **Offline-First & Self-Contained:** Runs as a single HTML file with automatic `localStorage` saving—works offline on desktop or installed as a mobile app via **Add to Home Screen**.
- **Save Slots & JSON Backups:** Supports multiple named run profiles, JSON file export/import backups, and one-click **Copy Sheet** formatting for sharing builds in Discord.
