# RaRa_UpgradeSystem – Overview Documentation

## System Purpose

The `RaRa_UpgradeSystem` manages all aspects of upgrades in *Tomebound*, including:

- **Permanent upgrades** earned through progression (Core Upgrades)
- **Temporary upgrades** found during runs (Upgrade Cards)
- **Retained gear** brought into runs once unlocked (Loadout Items)

This system enables:
- Asymmetrical builds and decision-making
- Long-term character growth through Core Fragments
- Designer-friendly tools for building new upgrades
- Clean separation of runtime logic, data, and editor tooling

---

## Upgrade Types

### Core Upgrades (Permanent)
- Unlocked between runs using **Core Fragments**
- Two types:
  - **Stat Boosts** (e.g., +Max Health)
  - **Skill Unlocks** (e.g., Double Dash)
- Persist permanently across all future runs
- New upgrades are revealed progressively as players advance

### Upgrade Cards (Temporary)
- Drafted after levels, found in chests, or purchased from merchants
- Three types:
  - **Stat Boosts**
  - **Equipment Items** (e.g., trinkets with effects)
  - **Skill Unlocks** (e.g., Arcane Sight: reveal secrets for 5 rooms)
- Assigned to **one character only** — encouraging unique builds per lizard wizard

### Loadout Items (Retained Gear)
- Unlocked by defeating district bosses for the first time
- Each victory unlocks a new **Loadout Slot**
  - 1st: Weapon
  - 2nd–4th: Items, Talismans, Trinkets, etc.
- Players select gear from previously discovered equipment to bring into new runs
- Gear effects can include stat modifiers, unique abilities, or passive buffs

---

## Folder & File Structure

```
[RaRa_UpgradeSystem]/
├── Scripts/
│   ├── UpgradeData/
│   │   ├── RaRa_CoreUpgradeProfile.cs
│   │   ├── RaRa_UpgradeCardProfile.cs
│   │   ├── RaRa_CoreFragmentData.cs
│   │   └── RaRa_LoadoutItemProfile.cs
│   ├── UpgradeRuntime/
│   │   ├── RaRa_UpgradeManager.cs
│   │   ├── RaRa_CoreUpgradeSystem.cs
│   │   ├── RaRa_UpgradeCardSystem.cs
│   │   ├── RaRa_LoadoutUpgradeSystem.cs
│   │   └── RaRa_UpgradeInventory.cs
│   ├── UpgradeUtils/
│   │   └── RaRa_UpgradeUtility.cs
├── Scriptable Objects/
│   ├── CoreUpgradeProfiles/
│   ├── UpgradeCardProfiles/
│   ├── CoreFragmentData/
│   └── LoadoutItemProfiles/
├── Editor/
│   ├── RaRa_CoreUpgradeEditorWindow.cs
│   ├── RaRa_UpgradeCardInspector.cs
│   └── RaRa_LoadoutItemInspector.cs
```

---

## Script & SO Responsibilities

| Script / SO Name                | Type         | Responsibility |
|--------------------------------|--------------|----------------|
| `RaRa_CoreUpgradeProfile`      | Profile (SO) | Defines a **permanent Core Upgrade**: stat boost or skill. |
| `RaRa_UpgradeCardProfile`      | Profile (SO) | Defines a **temporary Upgrade Card**: includes type, rarity, effects. |
| `RaRa_CoreFragmentData`        | Data (SO)    | Tracks spendable **Core Fragments** for each player profile. |
| `RaRa_LoadoutItemProfile`      | Profile (SO) | Stores persistent equipment players can bring into future runs. |
| `RaRa_UpgradeManager`          | Manager      | Oversees coordination between all upgrade systems (Core, Cards, Loadout). |
| `RaRa_CoreUpgradeSystem`       | System       | Applies and tracks Core Upgrade unlocks via Core Fragments. |
| `RaRa_UpgradeCardSystem`       | System       | Handles draft logic, card assignment, and temporary effect application. |
| `RaRa_LoadoutUpgradeSystem`    | System       | Validates loadout item equip rules and applies effects at run start. |
| `RaRa_UpgradeInventory`        | System       | Tracks all upgrade states for both characters during a run. |
| `RaRa_UpgradeUtility`          | Utility      | Shared filtering, formatting, and pool-management logic. |
| `RaRa_CoreUpgradeEditorWindow` | EditorWindow | Designer tool to create and manage Core Upgrades and progression visibility. |
| `RaRa_UpgradeCardInspector`    | Editor       | Custom Inspector to preview and configure Upgrade Cards. |
| `RaRa_LoadoutItemInspector`    | Editor       | Editor support for Loadout items and metadata. |

---

## System Flow Diagram

```mermaid
flowchart TD
    %% Scriptable Objects
    A1["RaRa_CoreUpgradeProfile"]
    A2["RaRa_UpgradeCardProfile"]
    A3["RaRa_CoreFragmentData"]
    A4["RaRa_LoadoutItemProfile"]

    %% Runtime Systems
    B1["RaRa_UpgradeManager"]
    B2["RaRa_CoreUpgradeSystem"]
    B3["RaRa_UpgradeCardSystem"]
    B4["RaRa_LoadoutUpgradeSystem"]
    B5["RaRa_UpgradeInventory"]
    B6["RaRa_UpgradeUtility"]

    %% Editor Tools
    C1["RaRa_CoreUpgradeEditorWindow"]
    C2["RaRa_UpgradeCardInspector"]
    C3["RaRa_LoadoutItemInspector"]

    %% Game Systems
    D1["Reward Draft UI"]
    D2["Chest Loot"]
    D3["Merchant UI"]
    D4["Upgrade Menu"]
    D5["Combat / Puzzle / Traversal"]
    D6["Loadout Equip UI"]

    %% Relationships
    A1 --> B2
    A2 --> B3
    A3 --> B1
    A4 --> B4

    B1 --> B2
    B1 --> B3
    B1 --> B4
    B2 --> B5
    B3 --> B5
    B4 --> B5

    B6 --> B2
    B6 --> B3
    B6 --> B4

    C1 --> A1
    C2 --> A2
    C3 --> A4

    B3 --> D1
    B3 --> D2
    B3 --> D3
    B2 --> D4
    B5 --> D5
    B4 --> D6
```

---

## Design Pillar Alignment

| Pillar                          | System Support |
|---------------------------------|----------------|
| **Player-Directed Variety**      | Upgrade choices after every level + loadout customization |
| **Dual-Character Synergy**       | Cards assigned to one lizard; unique builds per character |
| **Balanced Challenge**           | Each upgrade type touches combat, platforming, and puzzle performance |
| **Modular Progression & Replay** | Core Fragments + unlocks = long-term build personalization |

---


