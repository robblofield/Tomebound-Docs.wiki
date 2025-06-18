# Tomebound Game Design Document - Levels - Observatories
![1-0 observatory puzzle index](https://github.com/user-attachments/assets/034cf74c-094d-457e-93c2-ea83fa8c349a)

## 1.0 Observatory Puzzle Index

This secondary-level GDD relates only to game content relating to the `puzzles` found in `Observatory` levels of Tomebound. In the following pages you will find designs/ideas for puzzles that could be built for the game. They are sorted by `puzzle type` initially, and then alphabetically by their short descriptive title.

---
![1-1 puzzle type deduction](https://github.com/user-attachments/assets/f1878f47-2db3-4586-8dc9-72573a3d9877)


### 1.1 Puzzle Type: Deduction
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

