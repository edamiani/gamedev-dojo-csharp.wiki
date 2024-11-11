## Kata 1: Lambdas and Actions in Practice (Revised)
### Requirements
#### Character creation
Create two different characters, Warrior and Healer, _without using inheritance_. Instead, each character should have a PrimaryAction property (an Action) that holds a lambda representing a unique ability based on their role (e.g., attack for warriors and heal for healers).

#### Prioritize Actions Based on Health
Characters with health below 50 should attack first.
A designated healer character should prioritize healing the character with the lowest health.

#### Assign Primary Actions with Lambdas
The healer’s Action should call lambdas for finding and healing the character with the lowest health, while warrior characters can perform attack actions.

#### Invoke Actions Dynamically
Use each lambda function to dynamically call specific actions based on the character's role and health status.

### Expected Outcome
The student should:
- Use Actions to encapsulate unique character abilities, simulating polymorphism.
- Dynamically execute lambdas based on criteria such as character health and role, illustrating how lambdas can help create flexible and reusable code.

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
#### 1. Lambda Expressions
Lambda expressions are concise, inline functions that can be used to define and pass logic without creating a separate method. They’re useful for simple tasks like filtering, sorting, and small behavior customization. In this kata, lambdas are used to encapsulate logic within actions and to create flexible, reusable code blocks that handle actions like filtering characters based on health and prioritizing actions for certain characters.
Example:
```c#
character => character.Health < 50
```
This lambda expression checks if a character's health is below 50, serving as an inline function for filtering or sorting lists based on health.

#### 2. Actions
An Action is a delegate type in .NET that represents a method with no return value. Action can accept zero or more parameters, making it versatile for scenarios where you want to pass in or execute small, reusable methods. In this kata, Actions are assigned to characters as behaviors (like attack or heal), allowing each character to have its unique behavior defined inline with a lambda.

Example:
```c#
Action<Character> attackAction = character => Console.WriteLine($"{character.Name} is attacking first due to low health!");
```

Here, attackAction is an Action that takes a Character parameter and executes inline behavior based on that character’s health.

#### 3. Encapsulating Logic in Lambdas and Passing as Parameters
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

#### 4. PrimaryAction Property
By using an Action property within the Character class, we enable characters to perform unique, role-based abilities without needing complex class hierarchies. This property allows each character to have a custom action (like healing or attacking) that is defined by a lambda. The flexibility of PrimaryAction shows how Actions can add lightweight, in-line customization without additional subclasses or methods.

Example:
```c#
character.PrimaryAction = () => Console.WriteLine($"{character.Name} performs a powerful healing spell!");
```

Here, PrimaryAction is assigned a lambda representing a healing action, enabling polymorphic behavior without inheritance.


