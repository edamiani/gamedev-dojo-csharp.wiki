# 1. Kata 1 - Console Output and Input
## Requirements
1. Prompt the player to enter their name.
2. Read the player’s name from the console.
3. Greet the player using their name, displaying a personalized message.
4. Ask the player about their excitement level (from 1 to 10).
5. Read the excitement level and display a response based on the value:
    - 7 or higher: Display an enthusiastic response.
    - Lower than 7: Display a message encouraging the player.

## Expected Outcome
The program should ask for the player's name and excitement level, then respond accordingly. Example output might include:
```
Welcome, brave adventurer! What is your name?
> Arin
Greetings, Arin! Your journey begins now...
On a scale of 1 to 10, how excited are you to start this quest?
> 8
Fantastic! You seem ready to take on any challenge!
```

## C# Features
- **Console.WriteLine()**: Outputs text to the console. For example, `Console.WriteLine("Hello")` prints "Hello" on the screen.
- **Console.ReadLine()**: Waits for user input and returns it as a string, which can be stored in a variable.
- **String Interpolation (`$"{variable}"`)**: Allows embedding variables directly into strings for a clean and readable format.
- **int.Parse()**: Converts a string to an integer. It throws an error if the string isn’t a valid number, so it’s useful when the input is known to be numeric.

# 2. Mini-Kata 1 - Variable Practice
**Requirements:**
1. Declare and initialize variables for a character’s name, health points, attack power, magic ability status, and currency amount.
2. Use appropriate data types:
    - Name: `string`
    - Health Points: `int`
    - Attack Power: `float`
    - Is Paralyzed: `bool`
    - Currency Amount: `double`
    - Rank: `char`
3. Display each variable’s value on the console.

**Expected Outcome:** The program should display each variable’s name and value, confirming they are correctly declared and initialized. Example output:
```
Character Name: Arin
Health Points: 100
Attack Power: 15.5
Is Paralyzed: True
Gold Coins: 24.75
Rank: 'S'
```

**C# Features:**

- **Variable Declaration and Initialization**: Declares a variable (e.g., `int playerHealth`) and assigns it an initial value (e.g., `int playerHealth = 100`).
- **Data Types**: Introduces basic C# data types:
    - **string**: Text data (e.g., character name).
    - **int**: Integer values (e.g., health points).
    - **float**: Floating-point numbers for less precision, ending with an `f` (e.g., attack power).
    - **double**: More precise floating-point numbers for detailed values (e.g., currency).
    - **bool**: Boolean values `true` or `false` (e.g., to check if the character is paralyzed).
    - **char**: Single characters, useful for ranks or identifiers (e.g., rank).

### Note 1
In C#, private members and local variables usually follow the `camelCase` convention, where each word in a variable name begins with a capital letter, except for the first word (e.g., `unnecessarilyBigVariableName`). Private members usually also prepend an underscore to the variable name (e.g., `_unnecessarilyBigVariableName`). You can check Microsoft's C# coding conventions here:

[C# identifier naming rules and conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names#naming-conventions)

### Note 2
Boolean variables' names usually should start with `is`, `has`, or `should`, implying a question that can be answered with `true` or `false` (e.g., `isParalyzed`, `hasTarget`, `shouldFlee`).

# 3. Mini-Kata 2 - Variable Practice with Type Conversion
**Requirements:**

1. Declare and initialize the following variables:
    - Name: `string`
    - Health Points: `int`
    - Attack Power: `float`
    - Experience Points: `float`
    - Currency Amount: `double`
2. Demonstrate the following conversions:
    - Implicit Conversion: Convert `healthPoints` (int) to `double`.
    - Explicit Conversion (Casting): Convert `attackPower` (float) to `int`.
    - Using the `Convert` Class: Convert `experiencePoints` (double) to `int`.
    - Safe Conversion using `TryParse`: Parsing a `string` to a `double` by converting `"150.3333333"` to a `double` value.
    - Safe Conversion using `TryParse`: Attempt to parse an invalid string (e.g., the character's name) to an integer and check if it’s successful.
3. Display all variables and results of conversions in the console.

**Expected Outcome:** The program should show the result of each conversion with a message indicating how it was achieved. Example output:
```
Health as double (implicit conversion): 100
Attack Power as int (explicit conversion): 30
Experience as int (using Convert.Int32): 250
Currency Amount (parsed from string): 150.3333333
Parsing: Invalid conversion from string to double.
```

**C# Features**:
- **Implicit Conversion**: Automatically converts compatible types, such as `int` to `double`.
- **Explicit Conversion**: Casts incompatible types when the potential data loss is acceptable, like converting `float` to `int` with `(int)attackPower`.
- **Convert.ToInt32()**: Part of the `Convert` class, this method rounds numbers to the nearest integer for safer conversions than `int.Parse`.
- **TryParse()**: Safely converts a string by outputting `false` if the conversion fails. For example:
```c#
if (int.TryParse("123", out int result)) 
{ 
	/* result now holds 123 */ 
}
```

Depending on your operating system's configuration, the string "150.333333" might not be correctly converted to a `double` (for instance, if your country uses a comma as a decimal separator). To ensure it will be converted, you can instantiate a `NumberFormatInfo` and pass it to `double.TryParse()` like this (notice that this version of `double.TryParse()` takes four parameters instead of two):

```c#
var numberFormatInfo = new NumberFormatInfo
{
    CurrencyDecimalSeparator = "."
};

if(double.TryParse("150.333333", NumberStyles.Number, numberFormatInfo, out double result))
{
    currencyAmount = result;
}
```

# 4. Mini-Kata 3 - Conditionals Challenge
**Requirements:**

1. Declare a `playerLuck` variable with a value between 1 and 10.
2. Display a prompt asking the player if they want to attack an enemy (yes/no).
3. If the player chooses "yes," check the `playerLuck` value to determine the attack’s success:
    - If `playerLuck` > 7, display a message saying the attack was successful.
    - If `playerLuck` == 6 or 7, display a message saying the attack barely succeeded.
    - If `playerLuck` < 6, display a message saying the attack missed.
4. If the player chooses "no," display a message saying the player retreated.

**Expected Outcome:** The program should respond differently based on the player’s choice and `playerLuck` value. Example output:
```
You encounter an enemy! Do you want to attempt an attack? (yes/no)
> yes
Attempting to attack...
Success! Your attack hits the enemy.
```

**C# Features:**
- **if / else if / else**: These statements create multiple paths the program can follow based on conditions. For example:

```c#
if (playerLuck > 7) 
{ 
	/* code if true */ 
}
else if (playerLuck == 6) 
{ 
	/* code if true */ 
}
else 
{ 
	/* code if all previous statements are false */ 
}
```

- **String.ToLower()**: A .NET method that converts a string to lowercase, enabling case-insensitive comparisons by making both values lowercase before comparison.

# 5. Kata 2 - Variables and Data Types
**Requirements:**
1. Declare and initialize variables for a character’s attributes, using different data types:
    - Name: `string`
    - Level: `int`
    - Health Points: `float`
    - Experience Points: `double`
    - Magic Ability: `bool`
    - Rank: `char`
2. Display each attribute and its value in the console.
3. Calculate the total health points using the formula "Level * 20".
4. Calculate and display the points needed for the character to reach the next level.

**Expected Outcome:** Each attribute should be displayed, and the program should also calculate and display points needed for the next level. Example output:
```
Character Name: Lira
Level: 5
Health Points: 100
Experience Points: 1025.75
Has Magic Ability: True
Rank: A
Points needed to reach next level: 174.25
```

**C# Features:**
- **Arithmetic Operations**: Operations like addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`) are basic math operators in C#. For example, `pointsToNextLevel = nextLevelThreshold - experiencePoints`.

# 6. Mini-Kata 4 - Basic Loops
**Requirements:**

1. Use a `for` loop to spawn a specific number of enemies (e.g., 5).
    - Display a message for each enemy spawned, e.g., "Enemy #1 spawned!"
2. Use a `while` loop to spawn enemies until a certain condition is met (e.g., spawn 3 enemies).
    - Display a message for each enemy spawned, e.g., "Enemy #2 spawned!"

**Expected Outcome:** The program should display messages for each enemy spawned in both `for` and `while` loops. Example output:
```
Spawning enemies using a for loop:
Enemy #1 spawned!
Enemy #2 spawned!
Enemy #3 spawned!
Enemy #4 spawned!
Enemy #5 spawned!

Spawning enemies using a while loop:
Enemy #1 spawned!
Enemy #2 spawned!
Enemy #3 spawned!
```

**C# Features**:

- **For Loop**: Commonly used when the number of iterations is known in advance. For example:
```c#
for (int i = 0; i < 5; i++) 
{ 
	/* code to repeat 5 times */ 
}
```

- **While Loop**: Runs as long as the condition is true, used when the loop count depends on a variable. For example:
``` c#
while (enemiesSpawned < maxEnemies) 
{ 
	/* code to repeat until condition changes */ 
}
```

# 7. Kata 3 - Conditionals
**Requirements:**

1. Declare a `playerLuck` variable with a value between 1 and 10.
2. Present the player with choices when they encounter a treasure chest:
    - Choice 1: Open the chest.
        - If `playerLuck` > 7, display a success message for finding a rare gem.
        - If `playerLuck` >= 5, display a message for finding some gold.
        - If `playerLuck` < 5, display a message saying the chest was trapped.
    - Choice 2: Ignore the chest, displaying a message saying the player continued on their journey.
    - Choice 3: Leave the area, displaying a message saying the mystery was left unsolved.
3. Display an error message if the player enters an invalid choice.

**Expected Outcome:** The program should respond differently based on the player’s choice and `playerLuck`. Example output:
```
You find a mysterious treasure chest! What will you do?
1. Open the chest
2. Ignore the chest
3. Leave the area
> 1
You try to open the chest...
Success! The chest contains a rare gem.
```

**C# Features**:
- **Nested Conditionals**: Helps structure multi-level conditions. For example:
```c#
if (choice == "open")
{
    if (luck > 7) 
    { 
	    /* success outcome */ 
    }
    else if (luck >= 5) 
    { 
	    /* minor success outcome */ 
    }
    else 
    { 
	    /* failure outcome */ 
    }
}
```

# 8. Kata 4 - Loops
**Requirements:**

1. Use a `for` loop to simulate multiple waves of enemies (e.g., 3 waves), with each wave containing a set number of enemies (e.g., 4).
2. In each wave:
    - Display a message at the start of the wave.
    - Use an inner `for` loop to spawn each enemy in the wave, displaying a message for each one.
3. Add a short delay between waves to simulate a pause (optional).
4. After all waves are completed, display a victory message.

**Expected Outcome:** The program should simulate multiple waves of enemies, with a pause between each wave. Example output:
```
Wave 1 is starting!
  Enemy #1 has spawned.
  Enemy #2 has spawned.
  Enemy #3 has spawned.
  Enemy #4 has spawned.
Wave 1 completed. Preparing for the next wave...

Wave 2 is starting!
  Enemy #1 has spawned.
  Enemy #2 has spawned.
  Enemy #3 has spawned.
  Enemy #4 has spawned.
Wave 2 completed. Preparing for the next wave...

All waves completed! Victory is yours!
```

**C# Features**:
- **Nested For Loops**: Useful for two-dimensional or hierarchical data, such as waves of enemies. For example:
```c#
for (int wave = 1; wave <= totalWaves; wave++)
{
    for (int enemy = 1; enemy <= enemiesPerWave; enemy++)
    {
        // code to spawn each enemy in a wave
    }
}
```

- **Thread.Sleep**: Pauses the program for a specified duration (in milliseconds). For example, `Thread.Sleep(1000);` pauses for 1 second.

# 9. Exam Kata - Simple Console RPG
**Requirements:**

1. Initialize the player's and enemy's stats (health, attack power, etc.).
2. In a loop:
    - Display each character's current health.
    - Ask the player to choose an action (attack or heal).
        - If the player chooses to attack, reduce the enemy’s health.
        - If the player chooses to heal, increase the player’s health.
        - Display messages reflecting each choice.
    - Automatically have the enemy attack the player after the player’s turn.
    - Check if either character’s health is 0 or below after each action and end the game if so.
3. Display a win or loss message depending on the outcome.

**Expected Outcome:** The player should be able to play a simple RPG battle in the console, making choices until the game ends. Example output:
```
Hero's Health: 80
Goblin's Health: 50

Choose an action:
1. Attack
2. Heal
> 1
Hero attacks the Goblin!
Goblin takes 15 damage.

Goblin attacks Hero!
Hero takes 10 damage.
...
Congratulations! Hero has defeated the Goblin!
```

