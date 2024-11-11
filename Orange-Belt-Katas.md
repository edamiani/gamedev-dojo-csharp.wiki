## Kata 1: Lambdas and Actions in Practice (Revised)
### Requirements
#### Character creation
Create two different characters, Warrior and Healer, _without using inheritance_. Instead, each character should have a PrimaryAction property (an Action) that holds a lambda representing a unique ability based on their role (e.g., attack for warriors and heal for healers).

#### Prioritize Actions Based on Health
Characters with health below 50 should attack first.
A designated healer character should prioritize healing the character with the lowest health.
#### Assign Special Actions with Lambdas
The healer’s Action should call lambdas for finding and healing the character with the lowest health, while non-healer characters can perform attack actions.
#### Invoke Actions Dynamically
Use each lambda function to dynamically call specific actions based on the character's role and health status.

### Expected Outcome
Students should:
- Understand how lambdas can encapsulate code blocks (like loops) and be passed as parameters to perform specific tasks.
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
- Lambdas for Encapsulating Logic: Use lambdas to wrap loops and other logic, showing how lambdas can encapsulate and pass code blocks for filtering and processing characters based on conditions like health or role.
- Actions for Role-Based Special Actions: Assign a unique Action to each character’s SpecialAction property. This Action holds a lambda representing the character’s unique ability (e.g., healer vs. attacker), showcasing how lambdas provide lightweight flexibility in assigning custom behaviors.
- Dynamic Execution of Lambdas: Execute lambdas within FilterAndPerformActions to trigger different behaviors based on each character's current state, demonstrating how lambdas offer flexible, in-line behavior without additional methods.
- Encapsulate Loops as Lambdas: Encapsulate loops within lambdas that filter and sort characters based on specific criteria. Use lambdas to dynamically determine which characters need to take action based on their health and role.


