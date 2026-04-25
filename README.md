# 🎮 Pong Game (SFML - C++)

## 📌 Overview

This is a simple **Pong-style game** built using **C++ and SFML**.
The player controls a paddle (bat) to keep the ball in play. The goal is to score points by hitting the ball while avoiding losing lives.

---

## 🧠 Game Logic

* The **ball moves continuously** and bounces off walls
* The **player controls the bat** using keyboard input
* When the ball:

  * Hits the **top wall** → score increases
  * Hits the **bottom** → player loses a life
  * Hits the **bat** → ball bounces back

---

## 🎯 Features

* Smooth movement using **delta time**
* Collision detection (ball with walls & bat)
* Score tracking system
* Lives system
* Pause and restart functionality
* Dynamic UI text (score & lives)

---

## 🎮 Controls

| Key     | Action         |
| ------- | -------------- |
| ⬅ Left  | Move bat left  |
| ➡ Right | Move bat right |
| ⏎ Enter | Restart game   |
| ␣ Space | Pause / Resume |

---

## 📂 Project Structure

```
pong.cpp     → Main game loop and control logic
ball.h/.cpp  → Ball behavior (movement & collision)
bat.h/.cpp   → Bat (player paddle) control
```

---

## ⚙️ Requirements

* C++ Compiler (g++, MSVC, etc.)
* SFML Library (Graphics module required)

---

## ▶️ How to Run

1. Install SFML
2. Compile the project:

   ```bash
   g++ pong.cpp ball.cpp bat.cpp -o pong -lsfml-graphics -lsfml-window -lsfml-system
   ```
3. Run:

   ```bash
   ./pong
   ```

---

## 📸 Gameplay Flow

```
Start → Move Bat → Ball Bounces → Score ↑ → Miss Ball → Lives ↓ → Game Over
```

---

## 🚀 Future Improvements

* Add sound effects 🎵
* Add levels / increasing speed
* Add AI opponent 🤖
* Add menu screen

---

## 🧾 Summary

This project demonstrates:

* Game loop design
* Object-Oriented Programming (OOP)
* Collision detection
* Real-time rendering using SFML

---

## 👨‍💻 Author

Your Name
