# RaRa_UpgradeCardProfile – ScriptableObject Reference

The `RaRa_UpgradeCardProfile` is the core data asset used to define temporary Upgrade Cards in *Tomebound*. These cards appear as rewards after levels, in chests, or in shops, and can be assigned to individual characters during a run. They also serve as the basis for Loadout Items if retained post-run.

---

## Purpose

This ScriptableObject defines all designer-facing fields required to:
- Build modular, reusable upgrade cards
- Attach logic-modifying scripts
- Gate card availability based on unlock conditions
- Support rarity-based distribution logic

---

## Card Type Variants

| Type           | Description |
|----------------|-------------|
| **StatBoost**  | Direct increase to a defined stat |
| **Equipment**  | Passive or active item effects (e.g. burn aura, lifesteal trinket) |
| **SkillUnlock**| Adds a new mechanic or interaction (e.g. sneak, double jump, teleport) |

---

## Fields Overview

### General Metadata

| Field               | Type       | Description |
|---------------------|------------|-------------|
| `CardName`          | `string`   | UI display name |
| `CardID`            | `string`   | Unique internal reference |
| `CardType`          | `enum`     | `StatBoost`, `Equipment`, `SkillUnlock` |
| `Rarity`            | `enum`     | `Common`, `Rare`, `Epic` |
| `SkillsetTag`       | `enum`     | `Brutality`, `Intellect`, `Survivalist` |
| `FlavorText`        | `string`   | Optional lore for visual cards |
| `Description`       | `string`   | Description of gameplay impact |
| `Icon`              | `Sprite`   | Display icon for UI |

---

### Gameplay Fields

| Field                    | Type           | Description |
|--------------------------|----------------|-------------|
| `StatAffected`           | `enum?`        | If `StatBoost`, which stat is affected |
| `Amount`                 | `float`        | Value to apply or modify |
| `Duration`               | `int`          | Number of encounters effect lasts (0 = entire run) |
| `Stackable`              | `bool`         | Whether this can stack if drafted multiple times |
| `Cooldown`               | `float`        | Only used for active skill/equipment effects |
| `EquipmentSlot`          | `enum?`        | Slot if card can be equipped: `Weapon`, `Trinket`, etc. |
| `IsLoadoutEligible`      | `bool`         | Can this card be saved as a Loadout Item |
| `GameplayModifierScript` | `MonoScript`   | The logic or mechanic script to inject when active |

---

### Unlock & Drop Logic

| Field               | Type                           | Description |
|---------------------|--------------------------------|-------------|
| `RequiredCard`      | `RaRa_UpgradeCardProfile` (nullable) | Prerequisite card for this to be available |
| `AvailableInShop`   | `bool`                         | Can appear in Merchant pool |
| `AvailableInChests` | `bool`                         | Can appear in treasure chests |
| `AvailableInDrafts` | `bool`                         | Can appear as post-level draft card |

---

### Debugging / Tools

| Field                        | Type       | Description |
|-----------------------------|------------|-------------|
| `DebugNotes`                | `string`   | Internal notes for designers/devs |
| `DebugLogMessageTemplate`   | `string`   | Debug string that logs when card is activated (e.g. "{0} has been activated. Message: {1}") |

---

## Usage Tips

- All visual styling (e.g., card frames, rarity coloring) is handled by the reward UI system, not by the SO.
- The `GameplayModifierScript` field is where designers or engineers can hook in modular logic like temporary stealth, projectile spread, vision radius, etc.
- All restrictions on card visibility are controlled by `RequiredCard` and rarity drop logic.

---
