# RaRa Sprite Renamer Tool – User Guide

## Purpose

The **RaRa Sprite Renamer Tool** standardizes the filenames of incoming artist-provided spritesheets so they follow the required format for slicing and profile assignment. This ensures consistency across all stages of the character sprite workflow and enables batch processing across multiple actions and directions.

---

## Access

> Menu: `Tools > RaRa Games > Sprite System > 1. RaRa Sprite Renamer`

This tool is intended to be used **as the first step** when importing new character animations into the project.

---

## Accepted Naming Format

All filenames must be converted to:

`<CharacterName><Action><Direction>.png`

Examples:
> `HoodedDrifter_Run_Up.png`
> `Knight_Attack_DownRight.png`
> `Goblin_Death_Left.png`


---

## Usage Instructions

### 🔢 Step-by-Step

#### 1. **Select Spritesheets**
- Select one or more `.png` files in the **Project window**.
- These should be horizontal-row spritesheets provided by an artist.

#### 2. **Enter Character Name**
- Required.
- Auto-formats to remove spaces and capitalize each word (e.g., `peter parker` → `PeterParker`).

#### 3. **(Optional) Override Action**
- Enter a specific action to apply to all queued files.
- Leave blank to auto-detect from the filename (e.g., `Run`, `Walk`, `Attack`, etc.).

#### 4. **Define Direction Remaps**
- For each standard RaRa direction (`Up`, `Right`, etc.), you can enter a **custom search string** to help the tool match directions in artist filenames.
- Example: `"SidewaysRight"` → `Right`

#### 5. **Queue Files**
- Press **"Queue Selected PNGs"** to add them to the list.
- The tool will preview the rename result for each file.

#### 6. **Review and Rename**
- Review each file's rename status in the preview area.
- Press **"Rename Files"** to apply changes.

#### 7. **Clear Buttons**
- `Clear Queue`: Removes all queued PNGs.
- `Clear All`: Resets character name, action, direction overrides, and queue.

---

## Batch Capabilities

| Can Rename...              | Supported |
|----------------------------|-----------|
| Multiple Actions           | ✅         |
| Multiple Directions        | ✅         |
| Multiple Characters        | ❌ Only one at a time |

> 🧠 Tip: Run the tool once per character for multi-character projects.

---

## Direction Matching

| RaRa Direction | Typical Aliases (Auto-Matched)             |
|----------------|--------------------------------------------|
| `Up`           | North, N                                    |
| `UpRight`      | NorthEast, NE                               |
| `Right`        | East, E, R                                  |
| `DownRight`    | SouthEast, SE                               |
| `Down`         | South, S                                    |
| `DownLeft`     | SouthWest, SW                               |
| `Left`         | West, W, L                                  |
| `UpLeft`       | NorthWest, NW                               |

- Custom values **override** built-in matching.
- All matching is case-insensitive and ignores spaces, underscores, and dashes.

---

## Output

Renamed files will:
- Remain in their original folder
- Be renamed in place (no new copies)
- Appear as valid input for the next stage: **RaRa Sprite Slicer Tool**

---

## Example Workflow

| Input Filename               | Character Name | Action Override | Custom Match for Right | Final Name                     |
|-----------------------------|----------------|------------------|-------------------------|--------------------------------|
| `melee_east_64x64.png`      | HoodedDrifter  | Run              | `east`                  | `HoodedDrifter_Run_Right.png`  |
| `idle-northwest.png`        | Goblin         | *(auto)*         | *(default)*             | `Goblin_Idle_UpLeft.png`       |

---

## Common Pitfalls

- ❌ Leaving character name blank → No files renamed  
- ❌ Incorrect direction or misspelling → Skipped  
- ❌ Trying to batch rename files for multiple characters → Must run per character

---

## Next Step

➡️ Proceed to the [RaRa Sprite Slicer Tool – User Guide](RaRa_SpriteSlicerUserGuide.md)  
to automatically slice these renamed files into animation frames.

