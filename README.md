# OthelloGame

# 🎮 Othello Game (Java)

## 📌 Overview

This project is a Java implementation of the classic Othello (Reversi) board game. It includes a graphical user interface (GUI), client-server multiplayer support, and an AI opponent mode. The game follows standard Othello rules and demonstrates object-oriented programming, networking, and game logic design.

---

## 🚀 Features

- Interactive GUI-based gameplay
- Multiplayer support using client-server architecture
- AI opponent mode
- Valid move detection
- Automatic piece flipping logic
- Turn-based gameplay management
- Game session handling

---

## 🧠 Game Rules

- Played on an 8×8 board.
- Two players take turns placing pieces.
- Opponent pieces between two of your pieces are flipped.
- Game ends when no valid moves remain.
- Player with the most pieces wins.

---

## 🏗️ Project Architecture

### Core Components

- OthelloBoard.java — Board logic and game rules
- OthelloGame.java — Main game logic
- OthelloGameVsAI.java — AI gameplay implementation
- OthelloClientGUI.java — GUI interface
- OthelloClient.java — Client networking
- OthelloServer.java — Server handling multiplayer sessions
- PlayerHandler.java — Player communication management
- GameSession.java — Game state/session control

---

## 🛠️ Technologies Used

- Java
- Java Swing (GUI)
- Socket Programming
- Object-Oriented Programming

---

## ▶️ How to Run

### 1️⃣ Clone Repository

git clone https://github.com/BilalAhmadgit/OthelloGame.git

cd OthelloGame

---

### 2️⃣ Compile Project

javac *.java

---

### 3️⃣ Run Server (for multiplayer)

java OthelloServer

---

### 4️⃣ Run Client

java OthelloClientGUI

---

## 🎯 Learning Objectives

- Client-server architecture
- Network programming with sockets
- Game development logic
- Java GUI development
- Object-oriented design patterns

---

## ⭐ Future Improvements

- Smarter AI (Minimax algorithm)
- Improved UI/UX
- Online matchmaking
- Game replay system
- Score tracking

---

## 👨‍💻 Author

Bilal Ahmad  
GitHub: https://github.com/BilalAhmadgit

---

## 📜 License

This project is for educational purposes.
