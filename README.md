# TIC.ARENA 🎮

> Real-Time Multiplayer Tic-Tac-Toe with Biometric Authentication

A full-stack multiplayer gaming platform built for **CS6.201: Introduction to Software Systems** at **IIIT Hyderabad**. TIC.ARENA explores biometric authentication, real-time WebSocket communication, dual-database integration, and Elo-based competitive ranking — all wrapped around the classic game of Tic-Tac-Toe.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 Biometric Login | Passwordless facial recognition authentication |
| ⚡ Real-Time Multiplayer | Live lobby, matchmaking & gameplay via WebSockets |
| 📊 Elo Rating System | Dynamic skill-based rankings after every match |
| 🏆 Live Leaderboard | Global rankings with podium highlights |
| 🛡️ Server-Side Validation | Move verification to prevent client-side cheating |
| 🔄 Session Persistence | Seamless navigation with persistent login state |
| 🌗 Dark / Light Theme | Stored user preference across sessions |
| 📱 Responsive UI | Works across desktop and mobile browsers |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Frontend | HTML, CSS, JavaScript |
| Real-Time Communication | WebSockets |
| Relational Database | MySQL |
| Document Database | MongoDB |
| Package Manager | uv |
| ASGI Server | Uvicorn |

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/TIC.ARENA.git
cd project-deployers
```

### 2. Install Dependencies

This project uses [`uv`](https://github.com/astral-sh/uv) for fast, reliable dependency management.

```bash
pip install uv
uv sync
```

### 3. Configure Environment Variables

```bash
cp .env.example .env
```

Open `.env` and fill in your database credentials and any other required values.

### 4. Initialize the Database

```bash
mysql -u <username> -p identity_arena < schema.sql
```

### 5. Populate Initial Data

```bash
python harvester.py
```

This imports student metadata into MySQL and profile images into MongoDB.

### 6. Start Services

```bash
sudo service mysql start
sudo service mongod start
```

### 7. Run the Application

```bash
uvicorn backend.main:app --reload
```

### 8. Open in Browser

```
http://127.0.0.1:8000/frontend/HTML/index.html
```

---

## 📁 Project Structure

```
project-deployers/
├── backend/
│   ├── database/
│   │   ├── mongo_client.py           # MongoDB connection
│   │   └── mysql_client.py           # MySQL connection & queries
│   ├── phase3/                       # Game Logic
│   │   ├── websocket_manager.py      # WebSocket connections
│   │   ├── room_manager.py           # Game room management
│   │   ├── lobby.py                  # Lobby WebSocket handler
│   │   └── game.py                   # Game logic + rematch
│   ├── phase4/                       # Ratings
│   │   ├── elo.py                    # Elo calculation
│   │   ├── db.py                     # Rating queries
│   │   └── leaderboard.py            # Live leaderboard
│   ├── routes/
│   │   ├── lobby_routes.py
│   │   ├── game_routes.py
│   │   └── leaderboard_routes.py
│   ├── auth.py                       # Facial recognition login
│   └── main.py                       # FastAPI app setup
├── frontend/
│   ├── HTML/
│   │   ├── index.html                # Login page
│   │   ├── lobby.html                # Player lobby
│   │   ├── game.html                 # Game board
│   │   └── leaderboard.html          # Rankings
│   ├── Javascripts/
│   │   ├── script.js                 # Login logic
│   │   ├── lobby.js                  # Lobby logic
│   │   ├── game.js                   # Game logic
│   │   └── leaderboard.js            # Leaderboard logic
│   └── style.css                     # All styles + themes
├── utils/
│   └── facial_recognition_module.py
├── batch_data/
│   └── batch_data.csv                # Student data
├── harvester.py                      # Data scraper
├── schema.sql                        # Database schema
└── .env                              # Environment variables
```

---

## 🎮 How It Works

### 1. 🔐 Authentication
- The user captures a webcam image on the login page
- The backend compares the face against stored encodings using facial recognition
- On a successful match, a session is established and the user enters the lobby

### 2. 🏟️ Lobby & Matchmaking
- All online players are visible in the live lobby
- Any player can send a challenge to another in real time
- Accepted challenges spin up a dedicated game room via WebSocket

### 3. ♟️ Gameplay
- Tic-Tac-Toe moves are transmitted and validated server-side
- The game state stays perfectly synchronized between both players
- Post-match, players can request a rematch directly from the game screen

### 4. 📈 Ratings & Leaderboard
- Elo ratings are recalculated and stored after every match result
- The leaderboard refreshes live, with top-ranked players highlighted on the podium

---

## 📊 Elo Rating System

**Expected Score:**
```
E = 1 / (1 + 10 ^ ((opponent_rating - player_rating) / 400))
```

**Rating Update:**
```
R' = R + K × (Score - E)
```

| Parameter | Value |
|---|---|
| K-Factor | 32 |
| Default Rating | 1200 |
| Win | 1.0 |
| Draw | 0.5 |
| Loss | 0.0 |

---

## 🔐 Session Management

- Identity stored locally after successful facial authentication
- Sessions persist across page navigation without re-authentication
- Manual logout clears the session; disconnects are handled automatically
- Theme preference (dark/light) is stored independently of the session

---

## 📝 About

Developed as part of **CS6.201: Introduction to Software Systems** at **IIIT Hyderabad**.

This project demonstrates full-stack software engineering through the lens of a real-time multiplayer game — covering biometric authentication, WebSocket communication, relational and document database integration, server-side game validation, and Elo-based competitive ranking.
