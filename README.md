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
* `BuyNewMap.cs` — purchase a map with money. 
* `CarController.cs` — move counter, win/lose conditions, level state management, grid/axis movement logic and collision checks.
* `OpenScene.cs` — opening a new scene.
* `SelectLevel.cs` — level unlocking system.
* `SelectMap.cs` — map unlocking system.
* `SetCurrentLevel.cs` — level designation.
* `SetMoney.cs` — in-game currency logic.
* `StartGame.cs` — start of the game, display of victory/defeat.
