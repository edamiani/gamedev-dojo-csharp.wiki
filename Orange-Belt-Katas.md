## Kata 1: Lambdas and Actions in Practice
### Level 1 (Striped Yellow Belt)
Goal: Focus on introducing basic C# features, specifically Actions and lambdas, without applying SOLID principles.

**Requirements**

Character Creation:

- Create two characters, Warrior and Healer, without using inheritance.
- Each character should have a PrimaryAction property, an Action that holds a lambda representing a role-specific ability (e.g., attack for Warrior, heal for Healer).

Prioritize Actions Based on Health:

- Characters with health below 50 should attack first.
- The healer character should prioritize healing the character with the lowest health.

Invoke Actions Dynamically:

- Use each lambda to dynamically call specific actions based on character role and health status.

**Expected Skill Outcome**

- Learn to use Actions and lambdas to encapsulate unique abilities, simulating polymorphism without inheritance.
- Execute lambdas based on criteria such as character health and role, illustrating how lambdas create flexible and reusable code.

### Level 2 (Orange Belt)
Goal: Build on Level 1 by applying SRP and OCP for a more modular, maintainable design that follows SOLID principles.

**Requirements**
Refined Character Creation with SRP:

- Maintain Warrior and Healer characters, but separate each action into its own CharacterRole class (e.g., WarriorRole, HealerRole) that contains specific behavior properties, following SRP.

Encapsulate and Extend Actions Using OCP:

- Create specific Action properties within CharacterRole classes (e.g., AttackAction in WarriorRole and HealAction in HealerRole).
- HealerRole should contain a method or lambda to find and heal the character with the lowest health.
- Design the PrimaryAction as an Action that the character can perform independently based on health criteria, allowing new character roles to be added without modifying existing code.

Dynamic Action Execution:

- Dynamically execute the lambda in PrimaryAction, prioritizing actions based on health and role.

**Expected Skill Outcome**

- See how SRP and OCP improve modularity and maintainability by splitting character behaviors into focused role classes.
- Extend code functionality (e.g., adding new character roles) without modifying existing code, showcasing the power of OCP in real-world applications.

### Example Console Output
```
Starting actions based on character health...

Characters attacking first (health < 50):
Bran is attacking first due to low health! Health: 30
Dalia is attacking first due to low health! Health: 40

Dalia is prioritizing healing for Bran who has the lowest health.

Additional character actions based on role:
Arin is standing by with health: 90
Arin charges with a fierce attack!
Dalia is healing someone with low health!
Dalia performs a powerful healing spell!
Bran is attacking first due to low health! Health: 30
Bran charges with a fierce attack!
Cara is standing by with health: 70
Cara charges with a fierce attack!
```

### C# and .NET Features
**1. Lambda Expressions**

Lambda expressions are concise, inline functions that can be used to define and pass logic without creating a separate method. They’re useful for simple tasks like filtering, sorting, and small behavior customization. In this kata, lambdas are used to encapsulate logic within actions and to create flexible, reusable code blocks that handle actions like filtering characters based on health and prioritizing actions for certain characters.
Example:
```c#
character => character.Health < 50
```
This lambda expression checks if a character's health is below 50, serving as an inline function for filtering or sorting lists based on health.

You can also declare a statement lambda (i.e., a lambda that accepts a series of statements inside curly bracers):
```c#
// Equivalent to Action<Character, int>.
// An Action accepts parameters but has no return type.
(target, damage) => {
   Console.WriteLine($"{target.Name} suffered {damage} damage.");
}

// Equivalent to Func<Character, bool>.
// In a Func, the last parameter is always the return type.
(target) => {
   return character.Health < 50;
}
```

[Lambda Expressions - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions)

**2. Actions**

An Action is a delegate type in .NET that represents a method with no return value. Action can accept zero or more parameters, making it versatile for scenarios where you want to pass in or execute small, reusable methods. In this kata, Actions are assigned to characters as behaviors (like attack or heal), allowing each character to have its unique behavior defined inline with a lambda.

Example:
```c#
Action<Character> attackAction = character => Console.WriteLine($"{character.Name} is attacking first due to low health!");
```

Here, attackAction is an Action that takes a Character parameter and executes inline behavior based on that character’s health.

**3. Encapsulating Logic in Lambdas and Passing as Parameters**

By encapsulating code blocks (like foreach loops) in lambdas, we create flexible functions that can be reused and passed as parameters. This technique keeps the logic modular and allows for dynamic execution based on the character’s state or role without creating additional methods. This approach demonstrates how lambdas can act as small, flexible code units that are reusable across various parts of a program.

Example:
```c#
Action<List<Character>> lowHealthAttackers = chars =>
{
    foreach (var character in chars)
    {
        if (character.Health < 50)
        {
            attackAction(character);
        }
    }
};
```

This lambda encapsulates a foreach loop that finds characters with health below 50 and triggers an attackAction for each one, illustrating how lambdas simplify code reuse.

**4. PrimaryAction Property**
By using an Action property within the Character class, we enable characters to perform unique, role-based abilities without needing complex class hierarchies. This property allows each character to have a custom action (like healing or attacking) that is defined by a lambda. The flexibility of PrimaryAction shows how Actions can add lightweight, in-line customization without additional subclasses or methods.

Example:
```c#
character.PrimaryAction = () => Console.WriteLine($"{character.Name} performs a powerful healing spell!");
```

Here, PrimaryAction is assigned a lambda representing a healing action, enabling polymorphic behavior without inheritance.



## Kata 2: Delegates and Events in Practice
### Level 1 (Striped Yellow Belt)
Goal: Introduce basic C# features, specifically delegates and events, without applying SOLID principles.

**Requirements**

Character Creation:

- Create a Character class with properties for Name and Health.
- Implement a simple delegate called CharacterAction that represents a basic character action, like Attack.
- Define an event in the Character class called HealthChanged that triggers when the character's health changes.

Implement Basic Actions:

- Create a method Attack that reduces the health of a target character.
- The Attack method should use the CharacterAction delegate to perform the action.
- When a character is attacked, the HealthChanged event should be triggered.

Event Subscription:

- In your Program or GameManager class, create two characters and subscribe to their HealthChanged events.
- When the event is triggered, display a message indicating the character's new health.

**Expected Skill Outcome**
- Learn to define and use delegates to represent methods.
- Understand how to declare and trigger events within a class.
- Practice subscribing to events and handling them to respond to changes in object state.

### Level 2 (Orange Belt)
Goal: Build on Level 1 by applying Interface Segregation Principle (ISP) and Dependency Inversion Principle (DIP) for a more modular, maintainable design that follows SOLID principles.

**Requirements**

Refined Action Implementation with ISP:

- Create interfaces for different character actions, such as IAttack, IHeal, each with a method representing the action.
- Implement these interfaces in appropriate classes or roles (e.g., Warrior implements IAttack, Healer implements IHeal).

Encapsulate Events Using DIP:

- Create a GameEventManager class that manages event subscriptions and notifications.
- Characters should not directly handle event subscriptions; instead, they should depend on abstractions provided by interfaces.
- Use delegates and events to notify the GameEventManager of actions like Attack, Heal, or SpecialActionPerformed.

Dynamic Event Handling:

- The GameEventManager should handle events and provide appropriate responses, such as updating the game state or triggering other actions.
- Implement additional events, such as OnSpecialActionPerformed, to demonstrate how events can coordinate complex interactions.

**Expected Skill Outcome**

- See how ISP and DIP improve modularity by separating interfaces and reducing dependencies.
- Understand how to use delegates and events in conjunction with SOLID principles to create a flexible, maintainable event-driven system.
- Learn to manage event subscriptions and notifications through a centralized manager, enhancing decoupling.

### Example Console Output
```
Arin attacks Dalia for 10 damage.
[Event] Dalia's health changed to 90.

Dalia heals herself for 15 health.
[Event] Dalia's health changed to 105.

Arin performs a special action!
[Event] Arin's special action was performed.
```

### C# and .NET Features
**1. Delegates**

Delegates are type-safe function pointers that define the signature of methods that can be referenced. They allow methods to be passed as parameters and can be used to define callback methods.

Example:
```c#
public delegate void CharacterAction(Character target, int amount);
```

In this kata, the CharacterAction delegate represents actions that characters can perform on targets, such as attacking or healing.

**2. Events**

Events provide a way for a class to notify other classes or objects when something of interest occurs. They are based on delegates and can be subscribed to by multiple handlers.

Example:
```c#
public event Action<int> HealthChanged;
```

Here, HealthChanged is an event that gets triggered whenever a character's health changes. The event passes the new health value to subscribers.

**3. Event Subscription and Handling**

Subscribing to events allows objects to respond when the event is triggered. Event handlers are methods that match the delegate signature of the event.

Example:

```c#
character.HealthChanged += OnHealthChanged;

void OnHealthChanged(int newHealth)
{
    Console.WriteLine($"[Event] Character's health changed to {newHealth}.");
}
```

This code subscribes the OnHealthChanged method to the HealthChanged event of a character.

**4. Interfaces**

Interfaces define contracts that classes can implement. They help achieve ISP by ensuring classes only implement methods relevant to them.

Example:
```c#
public interface IAttack
{
    void Attack(Character target);
}
```

Classes like Warrior can implement IAttack to define attack behavior.

**5. Dependency Inversion Principle (DIP)**

DIP suggests that high-level modules should not depend on low-level modules but on abstractions. By using interfaces and a GameEventManager, we decouple classes and promote a more flexible architecture.



## Kata 3 - Introduction to Templates (Generics)
### **Level 1 (Striped Yellow Belt)**

**Goal**: Introduce **generics (templates)**, without applying SOLID principles.

**Requirements**

**Create a Generic Ability Container**:

- Design a simple generic class called `AbilityContainer<T>` that can store abilities of different types.
- Implement methods to **add**, **remove**, and **retrieve** abilities from the container.
- Use **generics** to ensure type safety while allowing flexibility in the types of abilities stored.

**Ability Implementation**:

- Define a base `IAbility` interface with properties like `Name` and `Effect` (both can be strings).
- Create at least two different ability classes inheriting from `IAbility`, such as `AttackAbility` and `HealAbility`.
- Instantiate abilities and add them to the `AbilityContainer<T>`.

**Display Abilities**:

- Implement a method to display all abilities stored in the container, showing their names and effects.

**Expected Skill Outcome**

- Understand the basics of **generics** and how to define a simple generic class.
- Learn how generics provide **type safety** while allowing flexibility in the types of objects stored.
- Gain experience in adding, removing, and retrieving items from a generic container.

---

### **Level 2 (Orange Belt)**

**Goal**: Build on Level 1 by applying **Single Responsibility Principle (SRP)**, **Open/Closed Principle (OCP)**, and **Dependency Inversion Principle (DIP)** for a more modular, maintainable design that follows SOLID principles.

**Requirements**

**Refined Ability Container with SRP**:

- Ensure that `AbilityContainer<T>` has a single responsibility: managing the storage of abilities.
- Separate the ability execution logic from the container by creating an `IAbilityExecutor` interface.

**Extendability with OCP**:

- Design the system so that new types of abilities can be added without modifying existing code.
- Use inheritance and interfaces to allow for new abilities (e.g., `BuffAbility`, `DebuffAbility`) to be integrated seamlessly.

**Dependency Inversion with DIP**:

- Depend on abstractions rather than concrete implementations.
- The `AbilityContainer<T>` should work with any type that implements an `IAbility` interface.
- Use generics to decouple the container from specific ability implementations.

**Implement Ability Execution**:

- Create an `IAbility` interface with a method `Execute(Character target)`.
- Implement the `Execute` method in each ability class, defining specific behaviors.
- Use an `AbilityManager` class to manage the execution of abilities, adhering to DIP by depending on the `IAbility` interface.

**Expected Skill Outcome**

- See how **SRP**, **OCP**, and **DIP** improve modularity and maintainability by structuring the code around interfaces and abstractions.
- Understand how to use **generics** to create flexible, type-safe containers that can work with a variety of types.
- Learn to design systems that are open to extension but closed to modification, allowing for easy integration of new features.

### Example Console Output
```
Adding abilities to the container...
- Added Attack: Slash Attack (Effect: Deals 15 damage)
- Added Heal: Healing Light (Effect: Restores 20 health)

Executing abilities...
- Using Slash Attack on Enemy. Enemy health is now 85.
- Using Healing Light on Ally. Ally health is now 120.

Listing all abilities in the container:
- Slash Attack (Effect: Deals 15 damage)
- Healing Light (Effect: Restores 20 health)
```

### **C# and .NET Features**

**1. Generics (Templates)**

Generics allow you to define classes, interfaces, and methods with placeholders for the type of data they store or use. This provides **type safety** without committing to actual data types in advance.

**Example**:
```c#
public class AbilityContainer<T>
{
    private List<T> abilities = new List<T>();

    public void AddAbility(T ability)
    {
        abilities.Add(ability);
    }

    public IEnumerable<T> GetAbilities()
    {
        return abilities;
    }
}
```

In this example, `AbilityContainer<T>` can store any type specified when an instance is created, ensuring type safety while maintaining flexibility.


## Kata 4 - Applying the Liskov Substitution Principle (LSP)

**Goal**: Understand and apply the **Liskov Substitution Principle (LSP)** by designing class hierarchies where derived classes can be substituted for their base classes without altering the correctness of the program.

### Description

#### Requirements
- Create a base class `Character` with a `PrimaryAction` method that will be overridden by derived classes.
- Add two methods to the `Character` class: `CalculateDamage()` and `UseMagic()`, as explained in the next section.
- Create three derived classes: `Warrior`, `Mage`, and `Healer` with methods `Attack`, `CastSpell`, and `Heal`, respectively. The `PrimaryAction` of each class should reflect/reference their correct behavior (i.e., attack, heal, cast spell) -- it's up to you to decide which language features will be used to achieve this goal.
- The Derived classes should abide to the contract (preconditions and/or postconditions) set by `CalculateDamage()` and `UseMagic()` in the `Character` class.

**1. Character Class Hierarchy with Contracts**

- **Base Class `Character`**:
    - **Properties**:
        - `Name`: The character's name.
        - `Strength`: Represents the character's strength attribute.
        - `Health`: The character's health points.
        - `Mana`: The character's mana points.
    - **Methods**:
        - `CalculateDamage()`: Virtual method that calculates the damage the character can inflict.
            - **Contract**: Must return a non-negative integer representing the damage amount.
        - `UseMagic()`: Virtual method for using magic by consuming mana.
            - **Contract**: Accepts a `manaCost` parameter that must be between `0` and the character's current mana.
- **Derived Classes**:
    - **Warrior**:
        - Overrides `CalculateDamage()` to add a damage bonus.
        - Adheres to the base class contracts.
    - **Healer**:
        - Overrides `CalculateDamage()` to reflect lower damage output.
        - Overrides `UseMagic(int manaCost)` to heal allies.
        - Ensures adherence to base class contracts by accepting any valid `manaCost` within the specified range.
    - **Mage**:
        - Overrides `CalculateDamage()` to add a damage bonus based on how much mana is used.
        - Overrides `UseMagic(int manaCost)` to perform spells.
        - Ensures adherence to base class contracts by accepting any valid `manaCost` within the specified range.

**2. Demonstrate LSP Compliance**
- Show that derived class instances (`Warrior`, `Healer`, `Mage`) can be used in place of `Character` without causing errors or unexpected behavior.
- Ensure that the behaviors of the derived classes meet the expectations set by the base class.

**3. Avoid LSP Violations**
- Ensure that method signatures in derived classes match exactly with those in the base class.
- Maintain the contracts specified in the base class methods without strengthening preconditions or weakening postconditions.
- If a derived class cannot fully adhere to the base class contract, reconsider the class hierarchy to avoid violating LSP.

#### Example Console Output
```
Arin's health: 100
Bran's health: 75
Cara's health: 50
Goblin's health: 150

Arin attacks Goblin with his mighty sword, doing 20 damage!
Goblin's health: 130.
Goblin swings his mace over Arin, doing 25 damage!
Arin's health: 75.
Bran casts a healing spell on Arin, recovering 50 HP!
Arin's health: 100.
Cara casts a fireball on Goblin, doing 60+12 (72) damage!
Goblin's health: 58.
```

### About the Liskov Substitution Principle (LSP)

**Definition**:

The Liskov Substitution Principle is the 'L' in the SOLID principles of object-oriented programming. It states:

> **"Objects of a superclass should be replaceable with objects of its subclasses without breaking the application."**

**Basic Ideas Behind LSP**:

- **Behavioral Substitutability**: Derived classes must be substitutable for their base classes. This means that the derived class should behave in a way that does not violate the expectations set by the base class.
    
- **Contracts and Invariants**:
    
    - **Preconditions**: Conditions that must be true before a method is executed.
    - **Postconditions**: Conditions that must be true after a method has executed.
    - **Invariants**: Conditions that must always be true for an object.
- **Method Signature Compatibility**:
    
    - Overridden methods must have the same signatures as the base class methods.
    - Return types and parameter types must match exactly in C#.
- **No Strengthening of Preconditions**:
    
    - Derived classes should not impose stricter requirements on input parameters than the base class specifies.
- **No Weakening of Postconditions**:
    
    - Derived classes should not provide less guarantee on the method's outcome than the base class.

**Important Takeaways**:

- **Adhering to Contracts**: When overriding methods, derived classes must honor the contracts defined in the base class methods.
    
- **Avoiding Unexpected Exceptions (not relevant for this kata)**: Overridden methods should not introduce new exceptions not specified by the base class, as this can lead to runtime errors when substituting derived classes.
    
- **Ensuring Method Signature Consistency**: Method signatures must match exactly to ensure substitutability and prevent compile-time errors.
    
- **Designing for Flexibility**: By adhering to LSP, you create flexible and maintainable code where components can be extended without modifying existing code.
    
- **Recognizing LSP Violations**:
    
    - **Strengthening Preconditions**: Imposing stricter input conditions in derived classes.
    - **Weakening Postconditions**: Providing weaker guarantees on outputs or side effects.
    - **Throwing New Exceptions**: Introducing exceptions not present in the base class methods.
