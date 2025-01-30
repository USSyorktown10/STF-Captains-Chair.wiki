Sure! Based on the provided content from the `stf_beta_dev.py` file and `snippet.txt`, I have compiled a detailed wiki for the game, covering various aspects such as gameplay mechanics, features, systems, and resources. Below is a structured wiki entry.

---

# Starfleet: Captain's Chair Wiki

## Overview
**Starfleet: Captain's Chair** is an immersive space adventure game where players take on the role of an independent commander. The objective is to build up ships, expand fleets, and become a formidable force in the universe, feared even by major factions. Players explore new worlds, engage in combat, gather resources, and undertake various missions to progress in the game.

## Gameplay Mechanics

### Core Features
- **Game Mode:** Single-player with immersive real-time mechanics.
- **Objectives:** 
  - Build and enhance your fleet.
  - Explore new star systems.
  - Complete various missions and quests.
  - Engage in space battles and trade.

- **Controls:** The game relies on both command-line interaction and menu-based navigation.

### Systems
- **Character Development:**
  - **Crew Management:** Players manage their crew, starting from loading data from `crew_list.json` and customizing the crew members.
  - **Battle Stats:** Players' battle performance is based on various stats such as firepower, accuracy, and evasion.

- **Combat Mechanics:** 
  - **Battle Preparation:** Players are briefed and prepared for battle with stats comparison for strategic decisions.
  - **Combat Engagement:** Battles are initiated with real-time commands and strategic positioning.

- **Resource Management:**
  - **Materials and Mining:**
    - Players gather materials like dilithium, parsteel, tritanium, and latinum.
  - **Trading:** Using trading posts for acquiring and exchanging materials.
  - **Ship Management:** Upgrading ship stats based on collected resources.

### Research and Development
- Players can research various technologies to improve ship capabilities and combat efficiency.
- **Research Levels:** Technologies can be advanced through multiple levels, increasing their effectiveness.

## Environment

### World Design
- **Setting:** A sci-fi universe featuring multiple star systems and diverse celestial environments.
- **Exploration:**
  - **Systems:** Explore star systems like Sol, Vulcan, Andor, Omicron II, and more.
  - **Missions:** Undertake missions such as mining materials, defeating enemies, and protecting convoys.

### Interactivity
- **Non-Player Characters (NPCs):** Interaction with various NPCs for trade, missions, and information.
- **Quests and Events:** Various missions and events are designed to progress the storyline and player's standing in the game.

## Community and Multiplayer

### Online Features
Currently, the game focuses on single-player experiences, but there is potential for future co-op or competitive features.

### Community Engagement
- **Events and Missions:** Periodic missions and events that players can participate in.
- **Community Boards:** (Hypothetical) Possible forums or boards for player interaction and assistance.

## Updates and Expansions
Future updates may include new systems, missions, and game mechanics to enhance the gameplay experience.

## Detailed Features and Functions

### Data Management
- **Loading and Saving Data:**
  - Json files like `user_data.json`, `system_data.json`, and `user_crew_data.json` manage game progress and configurations.
  
### Tutorial System
- An integrated tutorial guides new players through essential game mechanics and initial setup.

### Terminals and Commands
- **Clearing the Terminal:** Use `clear()` to refresh the terminal screen.
- **Subprocesses:** The game ensures required packages are installed through a subprocess call for `pip`.

### Mission List
- **Example Missions:**
  - Mine 100 Materials
  - Defeat Enemy Ships
  - Trade 200 Materials
  - Protect Dilithium Convoy
  - Survey Rings of Tarkalea XII

### Research System
- **Research Trees:** Various research options are available, with prerequisites for advanced technologies.

## Important Paths and Files
- **File Paths:**
  - Crew data: `crew_list.json`, `user_crew_data.json`
  - Game data: `user_data.json`
  - System data: `system_data.json`
  - Research data and costs are dynamically handled via functions.

### Costs and Upgrades
- **Upgrades Costs:**
  - Mining Laser: 15 dilithium
  - Health: 10 dilithium
  - Phaser: 20 dilithium
  - Warp Range: 15 dilithium