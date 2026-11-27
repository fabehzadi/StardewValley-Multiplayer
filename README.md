
# Stardew Valley Multiplayer 🌱

A multiplayer farming simulation game inspired by [Stardew Valley](https://www.stardewvalley.net/), developed in Java using the LibGDX framework as a team project for the Advanced Programming course.

The game combines farming, exploration, resource management, and real-time multiplayer interaction. Players can explore different environments, manage their farms, grow crops and fruit trees, experience changing seasons and weather conditions, and interact with other players in a shared game world.

## ✨ Features

### 🌾 Farming System
- Plant and grow different types of crops.
- Water crops and manage their growth stages.
- Grow fruit trees and harvest fruits.
- Harvest mature crops and collect resources.
- Support for seasonal crop growth.

### 🌍 World and Environment
- Multiple explorable maps and locations.
- Movement between connected maps.
- Dynamic day and night cycle.
- Seasonal changes throughout the game.
- Different weather conditions, including rain, snow, and storms.

### 👥 Multiplayer System
- Client-server architecture using Java Socket Programming.
- Concurrent client connections using multithreading.
- Public and private game lobbies.
- Real-time player position and state synchronization.
- Lobby creation, joining, and management.

### 💬 Chat System
- In-game chat interface.
- Public messaging between players.
- Private messaging between individual players.
- Real-time message exchange.

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Java | Core programming language |
| LibGDX | Game development framework |
| Java Socket Programming | Network communication |
| Multithreading | Concurrent client and server operations |
| JSON | Message serialization and communication |
| SQLite | User and character data storage |
| Tiled Map Editor | Game map design |
| Gradle | Build automation and dependency management |

## 📁 Project Structure

```text
StardewValley-Multiplayer/
│
├── assets/                 # Game assets, maps, textures and resources
│
├── core/
│   └── src/main/java/com/proj/
│       ├── Control/        # Game controllers
│       ├── Database/       # Database operations
│       ├── Enums/          # Enumerations
│       ├── managers/       # Game managers
│       ├── map/            # Map-related functionality
│       ├── Model/          # Game models and entities
│       ├── network/        # Multiplayer and networking
│       │   ├── chat/
│       │   ├── client/
│       │   ├── event/
│       │   ├── lobby/
│       │   ├── message/
│       │   └── multiplayerGame/
│       └── View/           # Game screens and user interface
│
├── lwjgl3/
│   ├── icons/
│   └── src/main/
│       ├── java/           # Desktop launcher
│       └── resources/
│
├── gradle/
│   └── wrapper/
│
├── build.gradle
├── settings.gradle
└── README.md
```

### Main Modules

- **core:** Contains the main game logic, models, controllers, maps, gameplay systems, and multiplayer implementation.
- **assets:** Stores game resources, including sprites, textures, maps, sounds, and configuration data.
- **lwjgl3:** Provides the desktop launcher for running the game.

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK)
- IntelliJ IDEA or another Java IDE
- Gradle (the project includes Gradle Wrapper)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   ```

2. Open the project in IntelliJ IDEA.

3. Import or synchronize the Gradle project.

4. Run the desktop launcher from the `lwjgl3` module.

## 👨‍💻 Team

This project was developed by a three-member team as part of the Advanced Programming course.

- Fatemeh Behzadi Dil
- Hannaneh Sheykhi
- Mahshid Karimi
Advanced Programming - Spring 2025

## 🎯 Inspiration

Inspired by [Stardew Valley](https://www.stardewvalley.net/), a farming and life simulation game.

## Original Repository

Originally developed as a team project for the Advanced Programming course.

[Original University Repository](https://github.com/advanced-programming-sut-2025/advanced-programming-phase-1-group-45)
