# Endless Tower RPG

## Overview

Endless Tower RPG is a turn-based role-playing game developed in Java, in which the player must climb a tower made up of progressively more challenging floors. Each floor contains an enemy that must be defeated in order to continue the ascent, while every fifth floor features a boss with stronger statistics than regular enemies.

During the game, the player can:
* Fight enemies
* Gain experience and gold
* Level up and improve their statistics
* Collect and use healing potions
* Save and load the game

The application provides a JavaFX graphical interface and a JSON-based persistence mechanism using Gson. The project is built with Gradle and was designed with a focus on modularity, maintainability, and future extensibility.

---

## Implemented Features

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

---

## Architectural Refactoring

About two months after completing the initial version of the project, the codebase was revisited to analyze design choices and improve the architecture according to SOLID principles, while preserving all existing game behavior.

Key architectural improvements include:

* **Controller Extraction:** Introduced `GameController` to decouple JavaFX event handling from `Main`, transforming `Main` into a dedicated Dependency Injection entry point.
* **Separation of Concerns:** Isolated floor and enemy generation by extracting `FloorGenerator` from `TowerManager`.
* **Single Responsibility in Combat:** Replaced duplicated attack logic in `Entity` with a unified combat pipeline managed by `TurnManager`, `CombatManager`, and `DamageCalculator`.
* **Enhanced Encapsulation:** Restricted direct access to internal `Stats` by exposing high-level operations directly on `Player` and `Entity` (e.g., `getAttackValue()`, `heal()`, `gainExperience()`).
* **Persistence & Domain Mapping:** Introduced `SaveDataMapper` to isolate DTO conversions from `GameEngine` and extended save states to include player inventory data.
* **Extensibility via Abstraction:** Introduced the `UsableItem` interface so that `GameEngine` and `Inventory` interact with consumable items polymorphically rather than coupling directly to `Potion`.

The refactoring was kept proportional to the project scope: minor implementation details were retained where additional abstractions would have introduced unnecessary complexity without tangible benefits.

---

# Project Structure

## `entity` Package

This package contains the classes representing the core entities within the game system, specifically the player and the enemies.

* `Entity`is an abstract base class that consolidates the common attributes and behaviors shared across all game entities. Both `Player` and `Enemy` share common attributes, such as name and statistics, and inherit common entity-related behavior from `Entity`. The class is defined as abstract because a generic entity is never instantiated directly in the game; concrete instances are always either a `Player` or an `Enemy`.

* `Player`represents the user-controlled character. It extends `Entity` to add player-specific functionality while inheriting common state and behaviors from the base class.

* `Enemy` extends `Entity` to represent game opponents. Beyond the shared characteristics defined in `Entity`, it includes specialized properties, most notably its type represented by `EnemyType`.

* `EnemyType`is an enumeration defining the distinct enemy categories available in the game (`GOBLIN`, `SKELETON`, `ORC`, `BOSS`). Using an enum is ideal here because enemy types represent a fixed, predefined set of values. Instead of creating separate subclasses for each category, the enum simply acts as an identifier for enemy classification.

* `Stats`encapsulates an entity's numeric attributes, such as current and maximum health, attack, defense, level, experience, and gold. A key design decision here was preferring composition over inheritance: statistics do not represent a specialized type of entity, so having `Player` or `Enemy` inherit from `Stats` would not represent the correct relationship between these classes. Instead, an entity *has-a* set of stats, meaning `Entity` holds a `Stats` instance as a field.
  By using composition, data and behaviors tightly coupled to numerical stats—such as taking damage, healing, gaining experience, leveling up, and managing currency—are cleanly encapsulated within `Stats`. This keeps state management centralized rather than scattering these responsibilities across `Player`, `Enemy`, and `Entity`.

---

## `combat` Package

This package contains the classes responsible for managing turn-based combat. Combat management has been decomposed into multiple components, each with a single, well-defined responsibility, preventing the core logic from accumulating inside a single monolithic class.

* `DamageCalculator` is strictly dedicated to calculating the damage produced by an attack. It operates independently of the current turn, the tower floor, or the consequences of the hit; it simply receives the required parameters and computes the resulting damage value. While this formula could have been embedded directly within `CombatManager`, doing so would have given `CombatManager` two distinct responsibilities: orchestrating attack flow and calculating damage. Separating these concerns ensures that future changes to the damage formula can be handled primarily within `DamageCalculator`, without affecting the overall combat coordination.

* `CombatManager`coordinates the execution of an individual attack. It addresses the operational question: what happens when one entity attacks another? It receives the attacker and defender instances, delegates to `DamageCalculator` to compute damage, applies that damage to the defender, and returns a `CombatResult` containing the details of the executed action.

* `TurnManager`provides higher-level coordination across the combat sequence. Its role is to manage turn order and evaluate the status of the participating entities, determining whether combat should proceed or conclude—such as when an entity's health reaches zero.

* `CombatResult`serves as a data holder for the outcome of a combat action. Following an attack, it encapsulates relevant metrics, such as damage dealt and the associated event message. Utilizing a dedicated class encapsulates combat output into a single object, making it straightforward to introduce additional properties in the future (such as critical hits or missed attacks) without changing the way combat results are represented and returned throughout the system.

---

## `inventory` Package

The `inventory` package groups together all components related to in-game items and their management. The core design principle is to separate item representation, inventory management, and loot generation, ensuring each class has a clearly defined responsibility.

* `Item`represents a generic game item and holds common information such as name and description. `Item` is implemented as a concrete class rather than an abstract one because there is no mandatory behavior that every subclass is forced to implement. Its primary purpose is to encapsulate shared attributes and allow the inventory system to handle all objects through a unified `Item` type.

* `Weapon`, `Armor` and `Potion` derive from `Item`. These subclasses introduce properties specific to their respective item types: `Weapon` includes an attack bonus, `Armor` provides a defense bonus, and `Potion` specifies the amount of health restored upon use. `Weapon` and `Armor` are currently prepared for future gameplay extensions, even though they are not actively used in the current gameplay. 

* `UsableItem`an important design decision involves `Potion`: a potion is not only a specific type of `Item`, but also possesses the ability to be used. To represent this capability, the `UsableItem` interface was introduced, defining the `use(Player player)` contract. `Potion` thus extends `Item` and implements `UsableItem`, decoupling item classification from item usability. This approach enhances extensibility—if a new consumable item is introduced in the future, it can simply extend `Item` and implement `UsableItem` without modifying the `Inventory` class or creating custom handling for each new item type.

* `Inventory`strictly responsible for managing the items currently owned by the player. Internally, it maintains a `List<Item>` and provides methods to add, remove, and retrieve items, as well as locate usable objects. To preserve encapsulation, any list returned to external caller classes is unmodifiable, preventing outside code from directly altering internal inventory state.
  Additionally, the method for counting potions was refactored. The inventory previously contained a dedicated `countPotions()` method, which created a direct dependency on the `Potion` class. This was replaced with a generic method: `countItems(Class<? extends Item> itemType)`. As a result, `Inventory` does not need prior knowledge of specific item types. For instance, the controller can query the potion count by passing `Potion.class`, while future code can count weapons, armor, or new item types without modifying `Inventory`.

* `LootGenerator`remains separate from `Inventory` due to its distinct responsibility: it determines which item is randomly dropped after combat. Conversely, `Inventory` strictly manages items once they have been acquired. Separating these concerns prevents mixing state management logic with random generation rules in a single class.

---

## `tower` Package

The `tower` package contains the components that represent and manage the tower structure within the game. The package design is organized around three distinct concerns: representing an individual floor, generating floor content, and managing player progression.

* `Floor`represents a single floor in the tower. Its primary responsibility is to hold the state of a given floor—specifically the floor number and the enemy the player must face. As a data-holding class, it does not handle the logic required to generate the floor or advance to the next level. Responsibilities such as enemy generation, progression management, combat handling, and state persistence are delegated to `FloorGenerator`, `TowerManager`, the `combat` package, and the `persistence` package, respectively. For this reason, `Floor` avoids unnecessary methods simply to make it a more "active" class; its sole role is to accurately represent a floor, which is sufficient for the current scope of the game.

* `FloorGenerator`handles the creation of each floor. It encapsulates the game's randomized generation rules to determine and instantiate the appropriate `Enemy` object, including spawning a boss every 5 floors. This separation cleanly distinguishes the concept of a floor from the process used to create it: `Floor` represents the final output, while `FloorGenerator` holds the rules to produce that output.

* `TowerManager`handles tower progression. This class maintains a reference to the current floor and coordinates all operations related to advancing through the tower.

---

To better organize the application, the project follows the MVC (Model-View-Controller) pattern, separating presentation, user interaction, and application/game logic.

## `model` Package

Within the project, the `model` package contains the classes that represent and coordinate the game's state and logic. It consists of `GameState` and `GameEngine`, each serving a different purpose.

* `GameState`represents the current state of the game. It holds references to the `Player` and the current `Floor`, allowing this information to be retrieved whenever needed. As the game progresses, the current floor changes, which `GameState` accommodates via `setCurrentFloor()`. The class does not contain the logic for managing combat, generating floors, or saving progress; its sole purpose is to represent the data describing the current game situation.

* `GameEngine`plays an active operational role. It acts as the central coordinator for the game's application logic: it receives requests from the `GameController`, inspects the current situation via `GameState`, and delegates specific operations to the components responsible for them. For example, it relies on `TurnManager` for combat, `TowerManager` for tower progression, `LootGenerator` for loot generation, and `SaveDataMapper` along with `SaveManager` for saving and loading.
  This design prevents `GameEngine` from becoming a monolithic class that directly implements every feature. Instead, its primary role is to orchestrate the various components while keeping the game state consistent.
  For instance, when the player attacks, `GameController` notifies `GameEngine`, which delegates the attack execution to `TurnManager`. Similarly, when the player advances to the next level, `GameEngine` instructs `TowerManager` to progress and generate the new floor, subsequently updating `GameState`.
  The same approach applies to persistence: `GameEngine` does not write to or read from the JSON file directly. Instead, it delegates these tasks to the dedicated components within the `persistence` package. This separation of concerns ensures that individual parts of the project can be modified easily without affecting the core game logic.

---

## `view` Package

The `view` package contains the classes responsible for the application's graphical user interface built with JavaFX. Its sole responsibility is to present the game state to the user and handle purely visual concerns, without embedding any core game rules. Compared to earlier implementations, the graphical presentation has been expanded with sprites, background artwork, animations, and visual effects to deliver a richer, RPG-tailored user experience.

* `GameView`represents the overall layout of the game's user interface: it houses the battle stage, the title header, floor information, player stats, action buttons, and the combat log. It leverages several JavaFX layout components, primarily organized via `VBox` and `HBox` containers. Crucially, it enforces a strict separation between presentation and application logic: action buttons do not execute game operations directly, but instead delegate events to `GameController`.

* `BattleView`manages the battle scene and its visual components. It is responsible for rendering the background, character placement, floating damage text, event notifications, and visual effects. It makes extensive use of JavaFX animation tools, including `TranslateTransition`, `FadeTransition`, `SequentialTransition`, and `ParallelTransition`. By leveraging `Runnable` callbacks, `BattleView` can execute follow-up actions during or after an animation without coupling combat logic to the View layer. `StackPane` was selected as the root container to seamlessly overlay multi-layered scene elements.

* `CharacterView`is a reusable UI component designed to visually represent any character, serving both the player and enemies. It displays the entity's name, level, health, experience, and sprite, providing dedicated methods to update these visual elements. The component includes custom health and experience bars along with tailored sprite rendering. It does not alter character state directly; it simply receives updated data and renders it, avoiding code duplication across separate `PlayerView` and `EnemyView` classes.

* `SpriteManager`handles graphical asset mapping, associating each `EnemyType` with its corresponding sprite asset. Rather than rendering UI elements directly, this utility class organizes asset retrieval, isolating image mapping from the core layout logic inside the View classes.

---

## `controller` Package

Within the project, the `controller` package contains the `GameController` class, which serves as the bridge between the graphical user interface and the core game logic.

* `GameController`captures user actions performed through the GUI, interprets them, and instructs the `GameEngine` on which operation to execute. Based on the outcome, it then updates the graphical elements via the view classes.
  Through this design, the user never interacts directly with the game logic. For example, when the player clicks the "Attack" button, neither the View handles the combat nor the Controller directly calculates the damage. Instead, `GameController` intercepts the click event, invokes the appropriate method on `GameEngine`, receives the combat result, and determines how the interface should react—such as displaying the damage dealt, triggering an attack animation, or transitioning to the enemy's turn.
  This same principle applies to all other available in-game actions, such as using a potion, purchasing a potion, saving, or loading a game. Thus, the Controller orchestrates the application workflow without containing the core game rules itself, which remain encapsulated within the model classes and specialized components.
  Another key responsibility of `GameController` is managing transitions between different game phases. For instance, following an attack, it checks whether the enemy is still alive. If the enemy is defeated, the Controller handles victory sequences, rewards, potential level-ups, loot generation, and advancement to the next floor. If the enemy survives, it coordinates the subsequent turn. Similarly, if the player is defeated, the Controller manages the Game Over state and updates the available GUI controls accordingly.
  In addition, `GameController` is responsible for keeping the UI synchronized with the underlying game state. The `updateUI()` method retrieves updated player and enemy data from `GameEngine` and forwards it to the corresponding Views. This ensures that elements such as the current floor, health points, level, experience, gold, potion count, and character sprites remain up to date.
  Finally, it is worth noting that `GameController` does not render animations directly. Here too, it fulfills a coordination role: it informs `BattleView` which animation to execute and specifies the follow-up actions once the animation completes. This separation ensures that application control logic remains decoupled from presentation-specific graphics logic.

---

## `persistence` Package

The `persistence` package handles saving and loading the game state. The persistence mechanism has been organized by separating responsibilities across several components: the interface defining the persistence service, the data structure representing saved state, the mapper converting between live game objects and persistent data, and the concrete implementation managing JSON file operations.

* `SaveManager`is an interface that defines the core persistence operations, namely `save()` and `load()`. Introducing this interface decouples the game from its concrete persistence implementation, making it possible to switch to a different save system in the future without modifying other parts of the application.

* `JsonSaveManager`the concrete implementation based on JSON and the **Gson** library. It focuses strictly on reading from and writing to the `savegame.json` file, using Gson for serialization and deserialization. Compared to earlier implementations, JSON handling has been decoupled from the core game logic, ensuring that classes like `GameEngine` do not interact directly with file I/O operations.

* `SaveData`serves as a dedicated Data Transfer Object (DTO) containing all the information required to restore a session—such as player statistics, the current floor number, and potion counts. It is structured specifically for persistence and does not directly mirror the runtime domain objects used during active gameplay.

* `SaveDataMapper`handles the conversion between the live game state and the persistent data structure. It transforms a `GameState` instance into a `SaveData` object during save operations and reconstructs the `Player` object from loaded data. This mapper separates data transformation logic from file management, resulting in a cleaner and more modular persistence architecture.

---

## Main Class

In the initial version, the `Main` class had a more central role in assembling and connecting the application's components.

Through refactoring, `Main` was transformed into a dedicated initialization and assembly entry point. Responsibilities have been distributed across specialized classes, leaving `Main` solely responsible for instantiating components and injecting their dependencies via constructors. This is clearly reflected in setup chains such as `FloorGenerator` $\rightarrow$ `TowerManager`, `DamageCalculator` $\rightarrow$ `CombatManager` $\rightarrow$ `TurnManager`, and the instantiation of `GameEngine` with all its required dependencies.

Additionally, presentation logic has been decoupled from the application core: `Main` creates `GameView` and `GameController`, configures the `Scene`, loads the CSS stylesheet, and displays the `Stage`, without directly executing any game rules.

---

## resources Directory

The `resources` directory contains the external assets used by the game's graphical user interface and is structured into two main subdirectories:

* **`css/`**: Contains `game.css`, which defines the visual styling for the JavaFX interface.
* **`images/`**: Houses the graphical assets used in the game, including player and enemy sprites, the dungeon background, and the potion icon.

This layer represents a significant enhancement over the initial implementation: the project was visually enriched with custom sprites, background artwork, visual effects, and a dedicated CSS stylesheet, giving the interface a polished RPG look and feel.

---

## Project Extensibility

The modular architecture and strict adherence to SOLID principles ensure that the system can be expanded with minimal changes to existing code:

* **New Enemy Types:** Add a value to `EnemyType` and register its sprite in `SpriteManager`. Custom spawning or procedural rules can be added directly inside `FloorGenerator` without altering `TowerManager` or `Floor`.
* **New Consumable Items:** Create a class extending `Item` and implementing `UsableItem`. The generic `Inventory.countItems(...)` method and `GameEngine` handle new item types dynamically without code modifications.
* **Equipment System:** `Weapon` and `Armor` are structured to extend `Item`. Activating full equipment mechanics only requires linking their stats through `Stats` encapsulation methods, leaving `Inventory` and `LootGenerator` untouched.
* **Combat Rules:** All damage logic is isolated in `DamageCalculator`. Adding critical hits, status effects, or elemental damage only requires updating this class, keeping `TurnManager` and `CombatManager` decoupled.
* **Alternative Persistence:** Implement a new `SaveManager` (e.g., SQLite or Cloud) and inject it via `Main`. `SaveDataMapper` keeps DTO conversions fully isolated from `GameEngine`.
* **UI Independence:** `GameController` completely decouples JavaFX from `GameEngine`, allowing future ports to web, mobile, or alternative GUI frameworks without modifying core game logic.

---

## Declaration of the Use of Artificial Intelligence Tools 
During the development of this project ChatGPT was used as a supporting tool. 
* Used to review the resulting architecture to make sure SOLID principles were respected, particularly Single Responsibility, Open/Closed, Dependency Inversion, and the use of composition over inheritance.
* Also used for technical support during the development and configuration of JavaFX and Gradle, as well as for code review, debugging, and understanding Java concepts and APIs used in the project. 
* Supported the graphical enhancement of the application, including graphical components, animations, visual effects, sprites, and CSS styling.
* Finally, ChatGPT was used to support the organization and refinement of the GitHub Wiki, including the translation and improvement of documentation and source-code comments into English.
