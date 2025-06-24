# RaRa Sprite Character Editor – User Guide

## Purpose

The **RaRa Sprite Character Editor** is used to connect animation frames (sliced sprites) to a `RaRa_SpriteCharacterAnimationProfile`. This profile stores animation data for a single character and is used by runtime systems to handle directional and action-based sprite animations.

---

## Access

> 🧭 Menu: `Tools > RaRa Games > Sprite System > 3. RaRa Sprite Character Editor`

---

## What Is a Character Animation Profile?

A `RaRa_SpriteCharacterAnimationProfile` is a ScriptableObject that holds:

- All animations for a character
- Each animation mapped to multiple directions (2, 4, or 8)
- Lists of frame-by-frame sprites per direction

The editor window provides tools to create, view, preview, and batch ingest data into this format.

---

## Key Features

✅ Create new profiles  
✅ Load existing profiles  
✅ Assign one action manually (e.g., `Run`)  
✅ Auto-ingest many actions via batch drop  
✅ Preview assigned frames by direction  
✅ Flip or rotate preview direction  
✅ Remove actions (admin mode)

---

## Step-by-Step Usage

### 1. Create or Load a Profile

- Use **"Create New Sprite Profile"** to generate a new profile asset
  - Choose a name
  - Select a save location
- Or use **"Load Existing Profile"** to pick one already in the project

---

### 2. Add a Single Action

Click **"Add Action"** to begin a step-by-step process:

#### 🪜 Action Steps

| Step                     | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| **Select Action Name**   | Choose a preset (Run, Idle, etc.) or type a custom action name              |
| **Select Direction Mode**| Choose: 2-Way, 4-Way, or 8-Way                                               |
| **Drop Sprites**         | Drop sliced sprites that match naming: `Character_Action_Direction_#.png`   |
| **Confirm Ingest**       | System assigns valid sprites per direction and logs skipped entries         |

> ✅ Example: `Knight_Run_Left_3.png` will be assigned to `Run → Left`

---

### 3. Use Batch Auto-Ingest (Optional)

Click **"Batch Auto-Ingest Multiple Actions"** to drop an entire set of sliced sprites or folders. The editor will:

- Scan and parse filenames
- Group actions and directions automatically
- List unrecognized entries
- Allow confirmation before committing

### ⚠ Expected Format:

> `<Character><Action><Direction>_<Frame>`
Example: `Goblin_Attack_DownRight_5.png`


---

## Sprite Preview Tools

Once a profile has animations:

- Use the **Action List** to select one
- View the preview pane
- Use the following controls:

| Tool         | Description                                    |
|--------------|------------------------------------------------|
| 🔁 `↻` Button | Rotate through directions (clockwise)          |
| ⇄ `⇄` Button | Flip between Left/Right (2-Way only)           |
| ◀ / ▶        | Step through frames                            |
| Frame Label  | Shows `Frame X / Y` and current direction      |

---

## Supported Formats

The editor supports 2-way, 4-way, and 8-way characters:

| Format  | Directions |
|---------|------------|
| 2-Way   | Left, Right |
| 4-Way   | Up, Down, Left, Right |
| 8-Way   | Up, UpRight, Right, DownRight, Down, DownLeft, Left, UpLeft |

> You can assign any subset based on character needs.

---

## Admin Mode

Enabling **Admin Mode** adds buttons to:

- ❌ Remove action clips from a profile
- 🛠 Quickly iterate and debug animation data

Use with caution on production profiles.

---

## Common Pitfalls

- ❌ Incorrect sprite naming → won't be ingested  
- ❌ Direction names not matching (e.g., "NE" instead of "UpRight")  
- ❌ Mixing different characters → only one character per profile  
- ❌ Unset target folder → creation fails silently  

---

## Example Ingest Table

| File Name                   | Parsed As                        | Result                        |
|-----------------------------|----------------------------------|-------------------------------|
| `Knight_Run_Left_0`         | Action: Run, Direction: Left     | ✅ Assigned                   |
| `Knight_Attack_DownRight_2` | Action: Attack, Direction: DownRight | ✅ Assigned             |
| `Goblin_Walk_Right_1`       | Character mismatch               | ❌ Skipped                    |
| `Knight_SpinUp_1`           | Invalid format                   | ❌ Skipped                    |

---

## Output

Once assigned, your profile stores:

- Actions (e.g., `Run`)
- For each action: directions (e.g., `Right`)
- For each direction: ordered sprite frames

This data drives runtime character animation systems.

---

## Next Steps

This concludes the front-end workflow for bringing sprites into the engine and assigning them to characters. The next step involves hooking up the sprites stored in your new character profile to an actual entity in the game so that they can be handled by the `RaRa_SpriteCharacterDisplay.cs` game object that sits on it. The documentation for that process is handled in a separate file.
