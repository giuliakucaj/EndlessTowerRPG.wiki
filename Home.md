# Endless Tower RPG

## Overview

**Endless Tower RPG** is a turn-based role-playing game developed in **Java**, in which the player must climb a tower composed of progressively more challenging floors. Each floor contains an enemy that must be defeated in order to continue the ascent, while every fifth floor features a boss with stronger statistics than regular enemies.

During the game, the player can:

* fight enemies;
* gain experience and gold;
* level up by improving their statistics;
* collect and use healing potions;
* save and load the game.

The project was developed using **Java 25**, **JavaFX**, **Gradle**, **Gson**, and **JUnit 5**, with a strong focus on modularity, maintainability, and extensibility.

---

# Project Architecture

The following diagram illustrates the logical architecture of the application. Main initializes the game, while GameEngine acts as the central coordinator, delegating specific responsibilities to the different components of the system.

```text
Main
 │
 ▼
GameEngine
 ├── entity
 ├── combat
 ├── inventory
 ├── tower
 ├── persistence
 └── view
```

`GameEngine` represents the core of the application. It coordinates the interaction between the different packages while delegating each responsibility to the appropriate component.

---

# Implemented Features

The current version of the project provides the following features:

* Turn-based combat system
* Progressive tower exploration
* Random enemy generation
* Boss generation every five floors
* Experience and level-up system
* Gold rewards
* Inventory management
* Healing potions
* Random loot generation
* Game saving and loading through JSON files
* Graphical user interface developed with JavaFX
# Project Structure

## `entity` Package

The `entity` package contains all the classes representing the game characters.

### Components

* **Entity** – Abstract base class shared by all game entities.
* **Player** – Player-controlled character.
* **Enemy** – Enemy encountered while climbing the tower.
* **EnemyType** – Defines the available enemy types.
* **Stats** – Stores character statistics, including health, attack, defense, level, experience, and gold.

### Design Choices

The abstract `Entity` class provides the common behavior shared by both the player and enemies, avoiding code duplication.

Character statistics are encapsulated within the `Stats` class, separating data from behavior and making the progression system easier to maintain and extend.

---

## `combat` Package

The `combat` package encapsulates all combat-related logic, keeping combat mechanics independent from the rest of the application.

### Components

* **CombatManager** – Coordinates combat actions.
* **DamageCalculator** – Computes the damage dealt during attacks.
* **TurnManager** – Manages the turn sequence.
* **CombatResult** – Stores the outcome of each combat action.

### Design Choices

Combat responsibilities are distributed across multiple specialized classes instead of being concentrated in a single component.

This design follows the **Single Responsibility Principle (SRP)** and allows new mechanics, such as critical hits or status effects, to be introduced with minimal impact on the existing code.

---

## `inventory` Package

The `inventory` package manages the player's items and rewards.

### Components

* **Item** – Base class for all game items.
* **Inventory** – Stores the player's items.
* **Potion** – Consumable item that restores health.
* **LootGenerator** – Generates random rewards.
* **Weapon** – Extension point for future weapons.
* **Armor** – Extension point for future armor.

### Design Choices

The inventory is built around the `Item` base class, making it easy to introduce new item types through inheritance.

Loot generation is handled independently by `LootGenerator`, reducing coupling and improving extensibility.

Although `Weapon` and `Armor` are not currently used during gameplay, they have been included to support future extensions of the equipment system.

---

## `tower` Package

The `tower` package manages the player's progression through the tower.

### Components

* **Floor** – Represents a tower floor and the enemy it contains.
* **TowerManager** – Manages floor progression and enemy generation.

### Design Choices

Tower progression is handled independently from combat and player management.

`TowerManager` is responsible for generating floors, scaling enemy difficulty, and spawning a boss every five floors, providing a gradual progression of challenge.

---

## `model` Package

The `model` package contains the core game logic.

### Components

* **GameState** – Stores the current game state.
* **GameEngine** – Coordinates the application's main functionalities.

### Design Choices

`GameEngine` acts as the central coordinator of the application, delegating specific responsibilities to specialized components rather than implementing every feature directly.

It collaborates with:

* `TurnManager` for combat;
* `TowerManager` for tower progression;
* `LootGenerator` for reward generation;
* `SaveManager` for game persistence.

`GameState` separates the game data from the logic that modifies it, improving maintainability and simplifying state management.

---

## `persistence` Package

The `persistence` package manages game saving and loading.

### Components

* **SaveManager** – Interface defining the persistence contract.
* **JsonSaveManager** – JSON-based implementation of the persistence system.
* **SaveData** – Stores the information required to reconstruct a saved game.

### Design Choices

The persistence layer separates abstraction from implementation.

The application communicates through the `SaveManager` interface, while `JsonSaveManager` provides the concrete implementation using the Gson library.

This architecture allows alternative persistence mechanisms, such as databases or cloud services, to be introduced without affecting the rest of the application.

---

## `view` Package

The `view` package contains the graphical user interface.

### Components

* **GameView** – Main game interface.
* **Main** – Initializes the application and connects the graphical interface to the game engine.

### Design Choices

The graphical interface is responsible only for presenting information and handling user interactions.

All game logic is delegated to `GameEngine`, ensuring a clear separation between presentation and application logic.

This design also makes it possible to develop future desktop, mobile, or web interfaces without modifying the game engine.
# Project Extensibility

One of the main goals of the project was to design a modular and easily extensible architecture.

The separation of responsibilities and the organization into independent packages allow new features to be introduced with minimal changes to the existing codebase.

The current architecture allows several future extensions, including:

* introducing new enemy types through `EnemyType`;
* adding new items derived from `Item`;
* implementing a complete equipment system using `Weapon` and `Armor`;
* extending the combat system by modifying `DamageCalculator`;
* introducing alternative persistence mechanisms through the `SaveManager` interface;
* implementing procedural floor generation with different layouts and mechanics.

The separation between the application logic (`GameEngine`) and the graphical interface (`GameView`) also enables the development of future desktop, mobile, or web versions without modifying the game engine.

---

# Testing

The project uses **JUnit 5** to verify the correct behavior of its components.

The current test suite focuses on the `Inventory` class and validates:

* adding items to the inventory;
* removing items from the inventory;
* counting the available potions.

Thanks to the modular architecture, test coverage can be easily extended to the remaining components of the application.

# Declaration of the Use of Artificial Intelligence Tools

During the development of this project, **ChatGPT** was used as a supporting tool for software design, implementation, debugging, documentation, and learning. Its use never replaced the author's independent design, implementation, testing, or validation of the project.

## 1. Design and Architecture

AI supported the discussion of architectural decisions by helping to define package organization, class responsibilities, and relationships between components.

Key design decisions included:

* **Tower model simplification:** Initially, both `Room` and `Floor` were considered as part of the game model. After evaluating different alternatives, the architecture was simplified by removing `Room` and keeping only `Floor`, resulting in a cleaner and more maintainable design.
* **Boss management:** Different approaches were evaluated before adopting the `EnemyType` enumeration instead of introducing a dedicated `Boss` class, resulting in a simpler and more extensible object model.

## 2. Development, Configuration, and Debugging

AI provided technical support during development, particularly for:

* JavaFX user interface development;
* Gradle project configuration;
* reviewing class organization after design changes;
* verifying code consistency following the `Room` → `Floor` refactoring.

All suggested solutions were manually reviewed, adapted when necessary, and validated through compilation, execution, and testing before being integrated into the project.

## 3. Documentation and Learning

AI also supported the preparation of the project documentation by assisting with:

* organizing the project Wiki;
* improving writing clarity and consistency;
* translating the documentation and source code comments into English.

Additionally, AI was used as a learning resource to deepen the understanding of key topics covered during the course, including:

* object-oriented programming;
* SOLID principles;
* modular software design;
* JSON-based persistence;
* JavaFX development.


