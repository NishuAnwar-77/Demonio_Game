# 🐼 DEMONIO — 2D Panda Platformer Game

**DEMONIO — Expect the Unexpected.**

Demonio is a 2D platformer game developed using Godot Engine 4.7.2. Players control an adorable panda character and navigate through 12 challenging levels filled with obstacles, traps, platforms, and unexpected challenges.

The game combines engaging platforming mechanics with a cute, cartoon-inspired visual style and an ash-and-blue color palette.

## ✨ Key Features

- 12 challenging and progressively difficult levels.
- Panda character with movement and jumping mechanics.
- Interactive platforms and trampoline bouncing.
- Dangerous spikes, obstacles, and triggered traps.
- Player death and level restart functionality.
- Level completion and progression system.
- Player profiles and progress tracking.
- Online global leaderboard.
- Score calculation based on completion time and deaths.
- User-friendly game interface.
- Pause, resume, and settings functionality.
- Online and offline player progress support.

## 🛠️ Technology Stack

| **Component** | **Technology** |
|---|---|
| Game Engine | Godot 4.7.2 |
| Programming Language | GDScript |
| Database | PostgreSQL |
| Backend | Supabase |
| Communication | REST API |
| Authentication | Supabase Anonymous Authentication |
| Development Environment | Visual Studio Code |
| Development Model | Iterative and Incremental Model |
| Platform | Windows PC |

## 🕹️ Game Controls

| **Key** | **Action** |
|---|---|
| A / Left Arrow | Move Left |
| D / Right Arrow | Move Right |
| Space | Jump |
| R | Restart Level |
| Esc | Pause / Resume |

## 🗄️ Database Integration

Demonio uses Supabase and PostgreSQL to manage player profiles, level progression, scores, and global rankings.

### Database Tables

- `players` — Stores player profiles and unlocked levels.
- `levels` — Stores information about all 12 levels.
- `player_progress` — Stores scores, completion status, gameplay time, and death counts.
- `demonio_completion_receipts` — Helps prevent duplicate processing of level completion requests.

### API Communication

The game communicates with Supabase through REST API requests using Godot's `HTTPRequest` system.

Database operations include:

- Player profile management.
- Level progression tracking.
- Score submission and retrieval.
- Level completion verification.
- Global leaderboard management.

Row Level Security (RLS) is used to restrict unauthorized access to player data.

## 🏆 Scoring System

Demonio uses a scoring system based on the player's completion time and number of deaths.

### Score Calculation

```text
Score = max(100, 1000 - (Deaths × 50) - (Seconds × 2))
```

**Scoring Factors:**

- Base Score: 1000 points.
- Death Penalty: 50 points per death.
- Time Penalty: 2 points per second.
- Minimum Score: 100 points.

Players can compete through the global leaderboard and improve their rankings by completing levels faster with fewer deaths.

## 📂 Project Structure

```text
demonio/
├── assets/
├── scenes/
├── scripts/
│   ├── levels/
│   ├── traps/
│   └── ui/
├── project.godot
├── export_presets.cfg
└── README.md
```

## 🚀 Installation and Running

### Windows Executable

1. Download the Windows game build.
2. Extract the downloaded ZIP file.
3. Open `Demonio.exe`.
4. Enter your email to register and start playing.

**Note:** Godot Engine and Visual Studio Code are not required to run the exported game.

### Running from Source Code

1. Clone or download this repository.
2. Install Godot Engine 4.7.2.
3. Open Godot Engine.
4. Select **Import**.
5. Locate the `project.godot` file.
6. Import the project.
7. Press **F5** to run the game.

## 📊 Software Development Methodology

Demonio follows the **Iterative and Incremental Software Development Model**.

The game was developed through multiple iterations, with each level designed, implemented, tested, and refined individually before proceeding to the next level.

This approach supports:

- Continuous improvement of gameplay.
- Early identification and correction of bugs.
- Progressive difficulty enhancement.
- Incremental feature development.
- Improved testing and quality assurance.

## 🔐 Security

Demonio incorporates several security mechanisms for its online services:

- Supabase Anonymous Authentication.
- Row Level Security (RLS).
- HTTPS-based REST API communication.
- Session-based player identification.
- Database-side score validation.
- Separate online and offline player progress.

These mechanisms help protect player information and maintain the integrity of online game data.

## 🎯 Project Objectives

The main objective of Demonio is to deliver an entertaining and challenging gaming experience while demonstrating practical knowledge of:

- Game development using Godot Engine.
- Object-oriented programming concepts.
- Game mechanics and level design.
- Database design and management.
- Backend integration using Supabase.
- REST API communication.
- Authentication and security.
- User interface design.
- Software engineering methodologies.

## 📌 Project Status

| **Component** | **Status** |
|---|---|
| Game Development | Completed |
| Level Design | 12/12 Completed |
| Database Integration | Completed |
| Global Leaderboard | Implemented |
| Player Progress Tracking | Implemented |
| Authentication | Implemented |
| Windows Deployment | Completed |

---
