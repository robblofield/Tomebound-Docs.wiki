# RaRa Sprite Character Editor – User Guide

## Purpose

The **RaRa Sprite Character Editor** is used to connect sliced sprite frames to a `RaRa_SpriteCharacterAnimationProfile`. This profile stores animation data for a single character and is used by runtime systems to drive directional and action-based animations using Unity sprite references.

---

## Access

> 🧭 Menu: `Tools > RaRa Games > Sprite System > 3. RaRa Sprite Character Editor`

---

## What Is a Character Animation Profile?

A `RaRa_SpriteCharacterAnimationProfile` is a ScriptableObject that holds:

- All animations for a single character
- Each animation mapped to multiple directions (2, 4, or 8)
- Frame-by-frame Unity sprite references (not saved as separate `.png` files)

This editor window provides the ability to create, manage, and populate these profiles from sliced texture atlases.

---

## Key Features

✅ Create new profiles  
✅ Load existing profiles  
✅ Batch auto-ingest actions and directions  
✅ Preview assigned frames and cycle directions  
✅ Flip or rotate direction for frame previews  
✅ Remove actions (in Admin Mode)

---

## Step-by-Step Usage

### 1. Create or Load a Profile

- Use **"Create New Sprite Profile"** to generate a new profile asset  
  - Choose a name  
  - Select a save location  

- Or use **"Load Existing Profile"** to pick one already created in your project

---

### 2. Batch Auto-Ingest Sprites

Use the **"Batch Auto-Ingest Multiple Actions"** workflow to assign sprite frames in bulk.

#### 🧩 How It Works:

1. **Drop your sliced sprites** (or a folder containing them) into the drop area.
2. The tool parses each file name into:
   - **Character Name**
   - **Action Name**
   - **Direction Label**
   - **Frame Index**

3. It groups them into animation clips per action and direction.
4. You can review results and confirm ingestion before saving.

---

### ⚠ Expected Input Format

> `<Character>_<Action>_<Direction>`

Example:

Knight_Run_Left.png



---

## Sprite Preview Tools

After ingestion, animations can be previewed using the built-in tools:

| Tool         | Description                                    |
|--------------|------------------------------------------------|
| 🔁 `↻` Button | Rotate through directions (clockwise)          |
| ⇄ `⇄` Button | Flip between Left/Right (2-Way only)           |
| ◀ / ▶        | Step through frames                            |
| Frame Label  | Shows `Frame X / Y` and current direction      |

---

## Supported Direction Formats

The editor supports 2-way, 4-way, and 8-way directional sprites:

| Format  | Directions |
|---------|------------|
| 2-Way   | Left, Right |
| 4-Way   | Up, Down, Left, Right |
| 8-Way   | Up, UpRight, Right, DownRight, Down, DownLeft, Left, UpLeft |

Designers can mix and match direction sets per character as needed.

---

## Admin Mode

Enabling **Admin Mode** allows for advanced editing:

- ❌ Remove actions from a profile  
- 🧪 Manually iterate/test frame previews  
- 🛠 Maintain and debug sprite sets

---

## Common Pitfalls

- ❌ Incorrect file naming → sprite skipped  
- ❌ Direction not matching RaRa format (e.g., `NE` instead of `UpRight`)  
- ❌ Sprites for multiple characters dropped together → only one character per profile  
- ❌ Missing frame numbers or duplicated names  
- ❌ Profile not selected → prevents ingesting

---

## Example Ingest Table

| File Name                      | Parsed As                        | Result         |
|--------------------------------|----------------------------------|----------------|
| `Knight_Run_Left_0`            | Action: Run, Direction: Left     | ✅ Assigned     |
| `Knight_Attack_DownRight_2`    | Action: Attack, Direction: DownRight | ✅ Assigned |
| `Goblin_Walk_Right_1`          | Character mismatch               | ❌ Skipped      |
| `KnightSpin_Up_1`              | Invalid format                   | ❌ Skipped      |

---

## Output

Once ingestion is complete:

- The `RaRa_SpriteCharacterAnimationProfile` stores:
  - Action names (e.g., `Run`)
  - For each action: directional sets
  - For each direction: an ordered list of sprite **references**

These references are used at runtime to animate characters through systems like `RaRa_SpriteCharacterDisplay`.

---

## Next Steps

✅ You’re now ready to hook your profile into a game entity.

Use the profile with:

- `RaRa_SpriteCharacterDisplay`
- Character animation logic
- Directional movement systems

> For guidance on runtime integration, refer to the [Character Display System Guide].
