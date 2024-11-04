# 0. Clean Code Principles

### 1. **Separation of Concerns**

- **Definition**: Different parts of the application should handle distinct tasks, reducing dependencies between parts.
- **When to Apply**: Always aim to separate concerns. For example, game logic, UI, and data storage should be in separate modules or classes.
- **Example**: Separate the code for rendering UI from the game logic by having a dedicated `Renderer` class or method that only handles display.

### 2. **Encapsulation**

- **Definition**: Restrict access to an object’s internal state and only expose necessary parts through public methods or properties.
- **When to Apply**: Apply encapsulation when a class’s internal workings don’t need to be accessible externally. Limit direct access to fields and use methods or properties to control access.
- **Example**: Use private fields for health or experience and expose only controlled access through public methods like `TakeDamage`.

### 3. **Meaningful Names**

- **Definition**: Use clear and descriptive names for classes, methods, variables, and other identifiers.
- **When to Apply**: Always. Avoid abbreviations or unclear naming that could lead to confusion. Use names that reflect the entity’s purpose.
- **Example**: Rename `dmg` to `damage` for clarity, and choose method names like `DealDamage` over generic names like `DoAction`.

### 4. **DRY (Don’t Repeat Yourself)**

- **Definition**: Avoid duplicating code by abstracting common logic into reusable methods or components.
- **When to Apply**: When the same code appears in multiple places. Consider creating helper functions, classes, or inheritance hierarchies to share code.
- **Example**: If code for printing player and enemy stats is repeated, refactor this into a `DisplayStats` method that both classes can use.

### 5. **KISS (Keep It Simple, Stupid)**

- **Definition**: Code should be as simple as possible, avoiding overcomplication.
- **When to Apply**: Always aim for simplicity, especially when tempted to add more features than necessary. Simplify complex logic and remove unnecessary conditions.
- **Example**: Avoid using complex design patterns for small projects; choose straightforward solutions unless complexity is truly needed.

### 6. **YAGNI (You Ain’t Gonna Need It)**

- **Definition**: Don’t add functionality until it’s necessary.
- **When to Apply**: When writing or refactoring code, resist adding speculative features. Instead, focus only on immediate requirements.
- **Example**: If planning to add an inventory expansion feature later, avoid prematurely creating complex inventory management methods. Only add them when the feature is necessary.

### 7. **Fail Fast**

- **Definition**: Design code to fail as early as possible when something goes wrong, using validations and error checking.
- **When to Apply**: When user input or external data could lead to unexpected states. Fail fast helps prevent bugs from propagating by catching issues early.
- **Example**: Validate user input in the `Main` method to ensure only numbers are used for choices and actions.

# 1. Mini-Kata 5 - Simple Methods

#### Requirements

1. Create a method named `Attack` that takes an `int` parameter called `damage` and prints a message showing the damage dealt.
2. Create another method named `Heal` that takes an `int` parameter called `healAmount` and prints a message showing the health restored.
3. In the `Main` method, call both `Attack` and `Heal` with sample values to see the output.

#### Expected Outcome

The program should output messages showing the damage dealt and health restored using the values passed into each method. For example:
```
Player dealt 15 damage!
Player healed 10 health points!
```

#### C# Features

- **Methods**: A reusable block of code that performs a specific task. Methods help organize code and make it modular. In this kata, each method performs a unique action: `Attack` deals damage, and `Heal` restores health.
- **Static methods**: Each method should be declared with the keyword `static`, meaning they can be called without creating an instance of the class.
- **Method Parameters**: Variables passed to methods, allowing different values to be used each time the method is called. Here, `damage` and `healAmount` parameters allow us to change the output based on the input values.

# 2. Kata 5 - Methods and Parameters

#### Requirements

1. Define a method named `AttackEnemy` that takes two parameters:
    - `string enemyName`: The name of the enemy being attacked.
    - `int damage`: The damage dealt to the enemy.
    - This method should display a message indicating the enemy name and the damage dealt.
2. Define a method named `HealPlayer` that takes two parameters:
    - `string playerName`: The name of the player being healed.
    - `int healAmount`: The amount of health restored.
    - This method should display a message indicating the player name and health restored.
3. In the `Main` method, call both `AttackEnemy` and `HealPlayer` with example values to demonstrate how parameters work.

#### Expected Outcome

The program should display messages showing the enemy attacked and damage dealt, as well as the player healed and health restored. For example:
```
Attacked Goblin and dealt 20 damage!
Player Arin healed 15 health points!
```
#### C#/.NET Features Used

- **Methods with Multiple Parameters**: Methods can accept multiple parameters, allowing for more detailed information in a single call. This helps make methods flexible and useful in different contexts.
- **String Interpolation (`$"{variable}"`)**: Embeds variables directly into strings to make messages more readable and maintainable.

# 3. Mini-Kata 6 - Arrays and Lists Practice

#### Requirements

1. Create an array of enemy names (e.g., "Goblin", "Orc", "Troll") and display each name using a loop.
2. Create a list of player inventory items (e.g., "Sword", "Shield", "Potion") and display each item in the list using a loop.
3. Add a new item to the inventory list (e.g., "Helmet") and display the updated list.

#### Expected Outcome

The program should display each enemy in the array and each item in the list. After adding an item, it should display the updated list. Example output:
```
Enemies:
Goblin
Orc
Troll

Player Inventory:
Sword
Shield
Potion

Updated Inventory:
Sword
Shield
Potion
Helmet
```

#### C#/.NET Features

- **Array**: A fixed-size collection of items of the same type. Arrays are useful for data that won’t change in size, like predefined enemies.
- **List**: A dynamically-sized collection of items. Lists are flexible and allow adding, removing, or updating items.
- **foreach Loop**: A loop that iterates over each element in a collection, useful for processing each item in arrays and lists without manually handling indexes.
- **List.Add**: A .NET method to add an item to the end of a list, demonstrating the dynamic nature of lists.

# 4. Kata 6 - Arrays and Lists

#### Requirements

1. Create an array of five enemy names (e.g., "Goblin", "Orc", "Troll", "Skeleton", "Dragon") and display each name using a loop.
2. Create a list to represent the player’s inventory with three initial items (e.g., "Sword", "Shield", "Potion").
    - Display the list of inventory items using a loop.
    - Add two more items to the inventory (e.g., "Helmet" and "Armor").
    - Remove one item (e.g., "Potion").
    - Display the updated inventory list.
3. Display the count of items in the inventory list after modifications.

#### Expected Outcome

The program should display each enemy in the array and each item in the list, followed by the updated list after adding and removing items. It should also show the total item count in the inventory. Example output:
```
Enemies:
Goblin
Orc
Troll
Skeleton
Dragon

Player Inventory:
Sword
Shield
Potion

Updated Inventory:
Sword
Shield
Helmet
Armor

Total Items in Inventory: 4
```

#### C#/.NET Features Used

- **Array**: A fixed-size collection, suitable for storing data that doesn’t change in length, like predefined enemy names.
- **List**: A dynamically-sized collection allowing additions and deletions, making it ideal for managing an evolving inventory.
- **foreach Loop**: A loop to iterate over each element in a collection, such as an array or list.
- **List.Add**: Adds a new item to the end of the list.
- **List.Remove**: Removes a specified item from the list.
- **List.Count**: A property that returns the current number of elements in the list.

# 5. Mini-Kata 7 - Object Instantiation

#### Requirements

1. Define a simple `Player` class with the following properties:
    - `Name` (string): The player's name.
    - `Health` (int): The player’s health points.
    - `Level` (int): The player’s level.
2. Define a simple `Enemy` class with the following properties:
    - `Type` (string): The type of enemy (e.g., "Goblin").
    - `Health` (int): The enemy’s health points.
    - `Damage` (int): The enemy’s attack damage.
3. In the `Main` method:
    - Create an instance of `Player`, setting initial values for `Name`, `Health`, and `Level`.
    - Create an instance of `Enemy`, setting initial values for `Type`, `Health`, and `Damage`.
    - Display the properties of both objects in the console.

#### Expected Outcome

The program should display the values for the player’s and enemy’s properties. For example:
```
Player Info:
Name: Arin
Health: 100
Level: 1

Enemy Info:
Type: Goblin
Health: 50
Damage: 10
```

#### C#/.NET Features Used

- **Classes**: A blueprint for creating objects with specific attributes and behaviors. Classes help organize data and methods relevant to an entity.
- **Properties**: Variables defined within a class that describe its state. Here, properties like `Name`, `Health`, and `Level` define the player’s state.
- **Object Instantiation (`new` keyword)**: Creates an instance of a class (an object). Each object can have different values for its properties.

# 6. Kata 7 - Classes and Objects

#### Requirements

1. Define a `Player` class with the following properties and methods:
    - **Properties**:
        - `Name` (string): The player's name.
        - `Health` (int): The player’s health points.
        - `Level` (int): The player’s level.
        - `Experience` (int): The player’s experience points.
    - **Methods**:
        - `Attack(int damage)`: A method that reduces an enemy’s health by a specified damage amount (you can display a message to simulate the attack).
        - `GainExperience(int exp)`: A method that increases the player’s experience by a specified amount and displays a message.
2. Define an `Enemy` class with the following properties and methods:
    - **Properties**:
        - `Type` (string): The type of enemy (e.g., "Orc").
        - `Health` (int): The enemy’s health points.
        - `Damage` (int): The enemy’s attack damage.
    - **Methods**:
        - `TakeDamage(int damage)`: A method that reduces the enemy’s health by a specified damage amount and displays a message if the enemy is defeated (i.e., `Health <= 0`).
3. In the `Main` method:
    - Create instances of `Player` and `Enemy` and initialize their properties.
    - Call `Attack` on the player to attack the enemy.
    - Call `TakeDamage` on the enemy to reduce its health.
    - Call `GainExperience` on the player to add experience points.

#### Expected Outcome

The program should display messages showing the player attacking the enemy, the enemy taking damage, and the player gaining experience. For example
```
Player Arin attacks the Orc and deals 20 damage.
Orc takes 20 damage. Remaining Health: 30
Player Arin gains 50 experience points.
```

#### C# Features Used

- **Classes with Methods**: Methods within classes allow objects to have behaviors specific to their roles. Here, `Attack`, `TakeDamage`, and `GainExperience` provide actions that `Player` and `Enemy` can perform.
- **Method Invocation on Objects**: Calls methods on instances of `Player` and `Enemy` to simulate interactions, like attacking and taking damage.
- **Conditional Logic in Methods**: The `TakeDamage` method includes a conditional statement to check if the enemy’s health has reached zero.

# 7. Kata 8 - Encapsulation and Access Modifiers

#### Requirements

1. Update the `Player` class:
    - **Private Fields**: Convert `Health`, `Level`, and `Experience` to private fields.
    - **Public Properties**: Create public properties for `Health`, `Level`, and `Experience` with appropriate getters and setters.
        - Ensure `Health` can be accessed but only modified within the class itself.
        - Ensure `Level` and `Experience` can be set by other classes but have validation in the setter to prevent negative values.
    - Create a private method `LevelUp()` that increases `Level` by 1 and resets `Experience` to 0.
    - Update `GainExperience(int exp)` to call `LevelUp()` if `Experience` reaches or exceeds 100.
2. In the `Main` method:
    - Create a `Player` instance and call `GainExperience` to test the level-up logic.
    - Try directly setting `Health` outside the class to verify encapsulation (this should produce an error if `Health` is correctly encapsulated).

#### Expected Outcome

The program should display messages showing experience gain and leveling up when experience reaches 100. Example output:
```
Player gains 50 experience points.
Player gains 60 experience points.
Congratulations! You leveled up to Level 2.
```

#### C#/.NET Features Used

- **Encapsulation**: Using private fields and public properties restricts direct access to sensitive data, ensuring control over how data is modified.
- **Access Modifiers (`public`, `private`)**: `public` makes methods or properties accessible outside the class, while `private` restricts access to within the class itself.
- **Property Validation**: Allows checks in the property setter to enforce specific conditions, like preventing negative values.
- **Calling Methods within Methods**: Calling `LevelUp()` from `GainExperience` demonstrates how methods can interact to manage class behavior.

# 8. Kata 9 - Object Instantiation with Additional Classes

#### Requirements

1. Define four classes: `Player`, `Enemy`, `NPC`, and `Merchant`.
2. **Player**:
    - Properties: `Name` (string), `Health` (int), and `Level` (int).
    - Method: `Attack` that takes an enemy name and deals damage.
3. **Enemy**:
    - Properties: `Type` (string), `Health` (int), and `Damage` (int).
    - Method: `TakeDamage` that reduces health and displays the remaining health.
4. **NPC**:
    - Properties: `Name` (string) and `Dialogue` (string).
    - Method: `Speak` that prints the dialogue.
5. **Merchant**:
    - Properties: `Name` (string) and `Inventory` (list of items).
    - Method: `Trade` that displays available items in inventory.

#### Expected Outcome

The program should allow instantiation of each class, demonstrating various actions like `Attack`, `TakeDamage`, `Speak`, and `Trade`. Example output:
```
Arin attacks Goblin and deals 20 damage.
Goblin takes 20 damage. Remaining health: 30
NPC says: Welcome to our village!
Merchant's inventory: Sword, Shield, Potion
```

#### C# Features Used

- **Classes and Properties**: Encapsulate data and behaviors in distinct classes with unique properties.
- **Methods**: Provide specific actions relevant to each class.

# 9. Kata 10 - Extracting Interfaces to Reduce Code Duplication

#### Requirements

1. Identify similarities among `Player`, `Enemy`, `NPC`, and `Merchant` from Kata 9.
2. Create interfaces for common behaviors:
3. Refactor classes to implement interfaces and demonstrate polymorphic behavior by calling `Speak` and `TakeDamage` through the interface.

#### Expected Outcome

The program should demonstrate consistent behavior across classes by invoking methods through interfaces. Example output:
```
Arin attacks Goblin and deals 20 damage.
Goblin takes 20 damage. Remaining health: 30
NPC says: Welcome to our village!
Merchant says: Ready to trade!
```
#### C# Features Used

- **Interfaces**: Define a contract for behaviors shared across different classes.
- **Polymorphism**: Allows calling shared methods like `Speak` or `TakeDamage` on different classes through interfaces.

# 10. Exam Kata - Text-Based Dungeon Crawler

#### Requirements

1. **Identify Shared Behaviors and Create Interfaces**:
    
    - Consider common actions for different character types (e.g., speaking, trading, and combat).
    - Design interfaces to represent these shared behaviors so that multiple classes can implement them based on relevant actions.
2. **Implement the Character Classes with Relevant Interfaces**:
    
    - **Player**: Represents the player with properties related to identity, health, level, and experience.
        - Implements combat methods like `Attack` and `TakeDamage` as well as unique methods like `Heal` and `GainExperience`.
    - **Enemy**: Represents hostile characters with properties like type, health, and damage.
        - Implements combat methods like `TakeDamage` and possibly a unique attack style if desired.
    - **NPC**: Represents non-combat characters who provide dialogue.
        - Implements a speaking method to interact with the player.
    - **Merchant**: Represents characters who offer trade options.
        - Implements both speaking and trading methods, allowing players to browse available items and purchase them.
3. **Game Logic in the `Game` Class**:
    
    - **Game Setup**:
        - Initialize the player based on user input.
        - Randomly spawn encounters with either enemies, NPCs, or merchants.
    - **Game Loop**:
        - If the player encounters an `Enemy`, engage in combat using `Attack` and `TakeDamage`.
        - If the player encounters an `NPC`, engage in a dialogue using `Speak`.
        - If the player encounters a `Merchant`, allow the player to view inventory and purchase items if they have sufficient resources.
    - **Game Over Condition**:
        - End the game if the player’s health reaches zero.

### Expected Outcome

The player interacts with various character types, including combat encounters with enemies, conversations with NPCs, and trades with merchants. Here’s an example of the expected flow and output:
```
Enter your name: Arin
Arin says: Ready for battle!

A wild Goblin appears with 30 health and 5 damage!

Choose an action:
1. Attack
2. Heal
> 1
Arin attacks the Goblin for 20 damage.
Goblin takes 20 damage. Remaining health: 10

The Goblin attacks Arin for 5 damage.
Arin takes 5 damage. Health left: 45

Choose an action:
1. Attack
2. Heal
> 1
Arin attacks the Goblin for 20 damage.
Goblin is defeated!

Arin gains 30 experience points.

...

You encounter a Villager.
Villager says: Welcome to our village!

...

You meet a Merchant.
Merchant says: Take a look at my wares.
Available items: Sword, Shield, Potion
```

#### C#/.NET Features Used

- **Classes and Objects**: `Player` and `Enemy` classes encapsulate attributes and actions, providing structured game logic.
- **Methods with Parameters and Return Types**: Methods like `TakeDamage` and `IsAlive` use parameters and return types to control interactions between player and enemy.
- **Random Class**: Used to randomly assign enemy stats in each round, creating variability in the game.
- **Game Loop with Exit Conditions**: The loop allows the player to continue playing until they choose to exit or their health reaches zero.
