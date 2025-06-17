# Tomebound Game Design Document - Levels - Observatories

## Observatory Puzzle Index
### Puzzle Type: Deduction
#### **"The Ancient Scales"**

**Puzzle Type:** Deduction / Weight Comparison
**District:** Midday / Dusk

---

##### **Overview**

In this Observatory chamber, the player is presented with **eight identical-looking rune weights** labeled in-engine **A through H**. One of these weights is **heavier than the others**.

Your task is to determine the **heavy rune** and place it onto the **Judgement Plate**—a special pressure plate linked to the Runegate. If correct, the Runegate opens and the puzzle is complete.

---

##### **Mechanics**

To assist you, the room provides access to a device known as the **Ancient Scales**—a mystical weighing platform capable of comparing groups of rune weights.

However, the **Ancient Scales may only be used twice per attempt.** After two uses, you must **commit your guess** by placing one weight onto the **Judgement Plate**.

---

##### **Rules & Failure Conditions**

* **You may use the Ancient Scales up to 2 times per attempt.**
* If the Scales are used a **third time**, all rune weights **disintegrate** and are replaced with a new randomized set.
* A failed attempt (via overuse or incorrect guess) triggers a **Unity event** logging a failure, impacting your **reward tier** for this Observatory.
* Players may retry the puzzle, but **each failure will degrade their performance rating**, reducing their chances of earning Rare or Epic-tier Intellect upgrades.

