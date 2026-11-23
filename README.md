# City Parking Puzzle (Prototype)

A mobile puzzle game prototype inspired by *Parking Jam*, built with **Unity (C#)**. Features grid-based vehicle movement, collision handling, move limits, and an in-game shop progression system.

## 📸 Gameplay Preview
<img width="464" height="240" alt="Гиф Car Parking" src="https://github.com/user-attachments/assets/dd057e88-5fbe-49e6-85e6-8aa02c253a86" />


## ⚙️ Key Features & Mechanics
* **Core Gameplay:** Grid/trajectory-based vehicle movement with strict collision detection, move counter, and win/lose state handling.
* **Meta-Gameplay & Economy:** In-game currency system earned by completing levels and an interactive shop to unlock high-difficulty stages.
* **Level Design:** 2 complete handcrafted levels set in a stylized city environment.

## 🎮 Controls
* **Mouse Drag / Touch Swipe:** Move vehicles forward or backward along their axis.

## 📂 Project Structure (Where to look)
The core C# scripts are located in `Assets/Scripts/`:
* `CarMovement.cs` — grid/axis movement logic and collision checks.
* `GameManager.cs` — move counter, win/lose conditions, and level state management.
* `ShopManager.cs` — in-game currency logic and level unlocking system.
