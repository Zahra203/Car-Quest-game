# Car-Quest-game
A console-based **Car Racing Game** built in **C++**, where players race against time and opponents while collecting coins to increase their score.   The game includes multiple tracks, difficulty levels, lap tracking, and a high-score system.
---

## 🎮 Features

- **Multiple Tracks** – 4 different tracks with varying difficulty levels.
- **Dynamic Opponents** – Opponent cars with randomized speed and movement.
- **Coin Collection** – Collect coins to increase your score.
- **Lap System** – Complete laps within a time limit to progress.
- **High Score Tracking** – Saves and displays top scores from previous plays.
- **Interactive Menu** – Choose tracks, view instructions, and see high scores.

---

## 🛠️ Technologies Used

- **Language:** C++
- **Libraries:**
  - `<iostream>`
  - `<conio.h>`
  - `<windows.h>`
  - `<time.h>`
  - `<fstream>`
  - `<string>`
  - `<chrono>`
  - `<thread>`
  - `<iomanip>`

---
## Gameplay Instructions
- A → Move Left
- D → Move Right
- Collect coins (*) to increase score.
- Avoid opponent cars (X).
- Complete laps within the time limit.
- Survive with your car’s health above 0.

----
## Game Flow
- Enter Name – Player inputs their name.
- Main Menu – Choose to play, view instructions, see high scores, or exit.
- Track Selection – Choose from 4 tracks with increasing difficulty.
- Gameplay – Avoid cars, collect coins, and finish laps.
- Game Over – Score is saved to scores.txt.

## Main Functions:
- setCursorPosition() – Places the cursor in the console window.
- DisplayBorder() – Draws game boundaries.
- DisplayCar() – Shows player’s car.
- DisplayCoins() – Shows coins on track.
- UpdateCoins() – Moves and manages coins.
- UpdateOpponentCars() – Moves opponent cars.
- PlayGame() – Main game loop.
- SaveScore() – Saves score to file.
- DisplayScores() – Shows saved scores.
- Instructions() – Displays how to play.
