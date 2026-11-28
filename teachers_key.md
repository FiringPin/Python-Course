# 🔑 Teacher's Key: Python Quest Solutions

Welcome, Teacher! This key contains working Python solutions for every quest and level-up challenge in **Python Quest: From Zero to Coder**. Use these to check student work, run demonstrations, or help students who are stuck.

> **💡 Teaching Tip:** Encourage students to try solving each quest on their own *before* looking at these solutions. The goal is learning through experimentation, not copying code.

---

## 📋 Table of Contents

| Module | Quest | Page |
|--------|-------|------|
| 1 | Digital Greeting Card | [Module 1](#module-1-digital-greeting-card) |
| 2 | Mad Libs Generator | [Module 2](#module-2-mad-libs-generator) |
| 3 | The Mystery Door | [Module 3](#module-3-the-mystery-door) |
| 4 | Number Guessing Game | [Module 4](#module-4-number-guessing-game) |
| 5 | The Super Calculator | [Module 5](#module-5-the-super-calculator) |
| 6 | Galactic Inventory | [Module 6](#module-6-galactic-inventory) |
| 7 | The Secret Diary | [Module 7](#module-7-the-secret-diary) |
| 8 | The Uncrashable Form | [Module 8](#module-8-the-uncrashable-form) |
| 9 | Automated Dice Roller | [Module 9](#module-9-automated-dice-roller) |
| Capstone | Final Boss Projects | [Capstone](#capstone-final-boss-projects) |

---

## Module 1: Digital Greeting Card

### Core Quest: Greeting Card

The core goal is simply multiple `print()` statements creating a visual shape. Here's a sample solution:

```python
# Digital Greeting Card - Module 1
# A fancy box greeting for the student

print("***************************")
print("*                         *")
print("*    WELCOME TO PYTHON!   *")
print("*   You are a Coder!      *")
print("*                         *")
print("***************************")
```

### Bronze: Simple Box

```python
# Bronze: A simple box with a message
print("-----------")
print("| Hello!  |")
print("-----------")
```

### Silver: Triangle or Heart Shape

```python
# Silver: A triangle made of symbols
print("    *    ")
print("   ***   ")
print("  *****  ")
print(" ******* ")
print("*********")
```

### Gold: PyBot Dialogue

```python
# Gold: PyBot introduces himself with a dialogue
print("***************************")
print("*                         *")
print("*   BEEP BOOP! I'm PyBot! *")
print("*   Your coding guide.    *")
print("*   Welcome to the quest! *")
print("*                         *")
print("***************************")
```

---

## Module 2: Mad Libs Generator

### Core Quest: Mad Libs

```python
# Mad Libs Generator - Module 2
name = input("Enter a name: ")
adjective = input("Enter an adjective: ")
place = input("Enter a place: ")
verb = input("Enter a verb: ")
food = input("Enter a food: ")

print("\n--- YOUR MAD LIBS STORY ---")
print(f"One day, {name} decided to visit {place}.")
print(f"It was a very {adjective} day.")
print(f"Suddenly, they saw a giant {food} and decided to {verb} as fast as they could!")
```

### Bronze: 3-Sentence Story

```python
# Bronze: 3-sentence Mad Libs
name = input("Enter a name: ")
color = input("Enter a color: ")
animal = input("Enter an animal: ")

print(f"\n{name} found a {color} {animal}.")
print(f"The {animal} was very friendly.")
print(f"{name} and the {animal} became best friends!")
```

### Silver: Number Input (int)

```python
# Silver: Mad Libs with a number input
name = input("Enter a name: ")
adjective = input("Enter an adjective: ")
place = input("Enter a place: ")
verb = input("Enter a verb: ")
food = input("Enter a food: ")
count = int(input("How many of that food did you see? "))

print("\n--- YOUR MAD LIBS STORY ---")
print(f"One day, {name} decided to visit {place}.")
print(f"It was a very {adjective} day.")
print(f"Suddenly, they saw {count} giant {food}s and decided to {verb} as fast as they could!")
```

### Gold: Two Story Paths (if PyBot)

```python
# Gold: Two story paths based on name
name = input("Enter a name: ")
adjective = input("Enter an adjective: ")
place = input("Enter a place: ")
verb = input("Enter a verb: ")
food = input("Enter a food: ")

if name.lower() == "pybot":
    print("\n--- PYBOT'S SPECIAL STORY ---")
    print(f"PyBot beeped through the {adjective} city of {place}.")
    print(f"He found a {food} and decided to {verb} like a robot!")
else:
    print("\n--- YOUR MAD LIBS STORY ---")
    print(f"One day, {name} decided to visit {place}.")
    print(f"It was a very {adjective} day.")
    print(f"Suddenly, they saw a giant {food} and decided to {verb} as fast as they could!")
```

---

## Module 3: The Mystery Door

### Core Quest: Three Doors

```python
# The Mystery Door - Module 3
door = input("Which door do you choose? (Red, Blue, or Green): ")

if door == "Red":
    print("You find a treasure chest! Win! 🏆")
elif door == "Blue":
    print("You walk into a room of sleepy dragons. Be quiet! 🐉")
elif door == "Green":
    print("You fall into a pit of slime. Game Over! 💚")
else:
    print("That door doesn't exist!")
```

### Bronze: Three Doors + Invalid Option

*(Same as core quest above)*

### Silver: Random Luck Factor (Red Door trap)

```python
# Silver: Mystery Door with random luck
import random

door = input("Which door do you choose? (Red, Blue, or Green): ")

if door == "Red":
    luck = random.randint(1, 2)
    if luck == 1:
        print("You find a treasure chest! Win! 🏆")
    else:
        print("It's a trap! The chest was a mimic! Game Over! 😱")
elif door == "Blue":
    print("You walk into a room of sleepy dragons. Be quiet! 🐉")
elif door == "Green":
    print("You fall into a pit of slime. Game Over! 💚")
else:
    print("That door doesn't exist!")
```

### Gold: Second Layer (Blue Door choice)

```python
# Gold: Mystery Door with second layer choices
door = input("Which door do you choose? (Red, Blue, or Green): ")

if door == "Red":
    print("You find a treasure chest! Win! 🏆")
elif door == "Blue":
    print("You walk into a room of sleepy dragons.")
    choice = input("Do you try to sneak past or wake them up? (sneak/wake): ")
    if choice.lower() == "sneak":
        print("You slip past quietly and find treasure! Win! 🏆")
    else:
        print("The dragons wake up and chase you away! Game Over! 🐉")
elif door == "Green":
    print("You fall into a pit of slime. Game Over! 💚")
else:
    print("That door doesn't exist!")
```

---

## Module 4: Number Guessing Game

### Core Quest: Guess the Number

```python
# Number Guessing Game - Module 4
import random

secret = random.randint(1, 20)
guess = None

print("I'm thinking of a number between 1 and 20!")

while guess != secret:
    guess = int(input("Enter your guess: "))
    if guess < secret:
        print("Too low! Try again.")
    elif guess > secret:
        print("Too high! Try again.")
    else:
        print("Congratulations! You guessed it! 🎉")
```

### Bronze: Basic Guessing Game

*(Same as core quest above)*

### Silver: 5 Attempt Limit

```python
# Silver: 5 attempt limit
import random

secret = random.randint(1, 20)
attempts = 0
max_attempts = 5

print("I'm thinking of a number between 1 and 20!")
print(f"You have {max_attempts} attempts.")

while attempts < max_attempts:
    guess = int(input("Enter your guess: "))
    attempts += 1
    
    if guess == secret:
        print(f"Congratulations! You guessed it in {attempts} tries! 🎉")
        break
    elif guess < secret:
        print("Too low!")
    else:
        print("Too high!")
    
    if attempts == max_attempts and guess != secret:
        print(f"Game over! The secret number was {secret}.")
```

### Gold: Track Attempts

```python
# Gold: Track number of attempts
import random

secret = random.randint(1, 20)
attempts = 0

print("I'm thinking of a number between 1 and 20!")

while True:
    guess = int(input("Enter your guess: "))
    attempts += 1
    
    if guess == secret:
        print(f"Congratulations! You guessed it in {attempts} tries! 🎉")
        break
    elif guess < secret:
        print("Too low! Try again.")
    else:
        print("Too high! Try again.")
```

---

## Module 5: The Super Calculator

### Core Quest: Four Functions

```python
# The Super Calculator - Module 5

def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    return a / b

# Main loop
while True:
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    op = input("Choose operation (+, -, *, /) or 'quit' to exit: ")
    
    if op.lower() == "quit":
        print("Goodbye!")
        break
    elif op == "+":
        print(f"Result: {add(num1, num2)}")
    elif op == "-":
        print(f"Result: {subtract(num1, num2)}")
    elif op == "*":
        print(f"Result: {multiply(num1, num2)}")
    elif op == "/":
        print(f"Result: {divide(num1, num2)}")
    else:
        print("Invalid operation!")
```

### Bronze: Four Basic Functions

*(Same as core quest above)*

### Silver: Power Function

```python
# Silver: Super Calculator with power function
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    return a / b

def power(a, b):
    return a ** b

# Main loop
while True:
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    op = input("Choose operation (+, -, *, /, **) or 'quit' to exit: ")
    
    if op.lower() == "quit":
        print("Goodbye!")
        break
    elif op == "+":
        print(f"Result: {add(num1, num2)}")
    elif op == "-":
        print(f"Result: {subtract(num1, num2)}")
    elif op == "*":
        print(f"Result: {multiply(num1, num2)}")
    elif op == "/":
        print(f"Result: {divide(num1, num2)}")
    elif op == "**":
        print(f"Result: {power(num1, num2)}")
    else:
        print("Invalid operation!")
```

### Gold: Division by Zero Safety

```python
# Gold: Super Calculator with division safety
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

def multiply(a, b):
    return a * b

def divide(a, b):
    if b == 0:
        return "Error: Division by zero is forbidden magic!"
    return a / b

# Main loop
while True:
    num1 = float(input("Enter first number: "))
    num2 = float(input("Enter second number: "))
    op = input("Choose operation (+, -, *, /) or 'quit' to exit: ")
    
    if op.lower() == "quit":
        print("Goodbye!")
        break
    elif op == "+":
        print(f"Result: {add(num1, num2)}")
    elif op == "-":
        print(f"Result: {subtract(num1, num2)}")
    elif op == "*":
        print(f"Result: {multiply(num1, num2)}")
    elif op == "/":
        print(f"Result: {divide(num1, num2)}")
    else:
        print("Invalid operation!")
```

---

## Module 6: Galactic Inventory

### Core Quest: Spaceship Inventory

```python
# Galactic Inventory - Module 6

spaceship = {"Fuel": 100, "Oxygen": 50}
crew_members = ["Captain Nova", "Engineer Rex"]

while True:
    print("\n--- SPACESHIP INVENTORY ---")
    print("1. Add Item")
    print("2. Remove Item")
    print("3. Check Inventory")
    print("4. Add Crew Member")
    print("5. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        item = input("Enter item name: ")
        qty = int(input("Enter quantity: "))
        if item in spaceship:
            spaceship[item] += qty
        else:
            spaceship[item] = qty
        print(f"Added {qty} {item}(s)!")
    
    elif choice == "2":
        item = input("Enter item name to remove: ")
        if item in spaceship:
            qty = int(input(f"How many {item} to remove? "))
            spaceship[item] -= qty
            if spaceship[item] <= 0:
                del spaceship[item]
                print(f"{item} removed entirely!")
            else:
                print(f"Removed {qty} {item}(s). {spaceship[item]} remaining.")
        else:
            print("Item not found in inventory!")
    
    elif choice == "3":
        print("\n--- CURRENT INVENTORY ---")
        for item, qty in spaceship.items():
            print(f"{item}: {qty}")
        print("\n--- CREW MEMBERS ---")
        for member in crew_members:
            print(f"- {member}")
    
    elif choice == "4":
        name = input("Enter crew member name: ")
        crew_members.append(name)
        print(f"{name} joined the crew!")
    
    elif choice == "5":
        print("Goodbye, Captain!")
        break
    
    else:
        print("Invalid option!")
```

### Bronze: Basic Add/Remove

*(Core quest above covers Bronze)*

### Silver: Search Feature

```python
# Silver: Galactic Inventory with search
spaceship = {"Fuel": 100, "Oxygen": 50}
crew_members = ["Captain Nova", "Engineer Rex"]

while True:
    print("\n--- SPACESHIP INVENTORY ---")
    print("1. Add Item")
    print("2. Remove Item")
    print("3. Check Inventory")
    print("4. Search Item")
    print("5. Add Crew Member")
    print("6. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        item = input("Enter item name: ")
        qty = int(input("Enter quantity: "))
        spaceship[item] = spaceship.get(item, 0) + qty
        print(f"Added {qty} {item}(s)!")
    
    elif choice == "2":
        item = input("Enter item name to remove: ")
        if item in spaceship:
            qty = int(input(f"How many {item} to remove? "))
            spaceship[item] -= qty
            if spaceship[item] <= 0:
                del spaceship[item]
                print(f"{item} removed entirely!")
            else:
                print(f"Removed {qty} {item}(s).")
        else:
            print("Item not found!")
    
    elif choice == "3":
        for item, qty in spaceship.items():
            print(f"{item}: {qty}")
    
    elif choice == "4":
        item = input("Enter item name to search: ")
        if item in spaceship:
            print(f"Yes! You have {spaceship[item]} {item}(s).")
        else:
            print(f"No {item} in the vault.")
    
    elif choice == "5":
        name = input("Enter crew member name: ")
        crew_members.append(name)
        print(f"{name} joined the crew!")
    
    elif choice == "6":
        print("Goodbye!")
        break
    
    else:
        print("Invalid option!")
```

### Gold: Trade System

```python
# Gold: Galactic Inventory with trade system
spaceship = {"Fuel": 100, "Oxygen": 50, "Scrap Metal": 50}
crew_members = ["Captain Nova", "Engineer Rex"]

while True:
    print("\n--- SPACESHIP INVENTORY ---")
    print("1. Add Item")
    print("2. Remove Item")
    print("3. Check Inventory")
    print("4. Trade Items")
    print("5. Add Crew Member")
    print("6. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        item = input("Enter item name: ")
        qty = int(input("Enter quantity: "))
        spaceship[item] = spaceship.get(item, 0) + qty
    
    elif choice == "2":
        item = input("Enter item name to remove: ")
        if item in spaceship:
            qty = int(input(f"How many {item} to remove? "))
            spaceship[item] -= qty
            if spaceship[item] <= 0:
                del spaceship[item]
    
    elif choice == "3":
        for item, qty in spaceship.items():
            print(f"{item}: {qty}")
    
    elif choice == "4":
        give = input("Enter item you want to trade away: ")
        get = input("Enter item you want to receive: ")
        if give in spaceship and spaceship[give] >= 10:
            spaceship[give] -= 10
            spaceship[get] = spaceship.get(get, 0) + 1
            print(f"Traded 10 {give} for 1 {get}!")
        else:
            print("Trade failed! You need at least 10 of the item to trade.")
    
    elif choice == "5":
        name = input("Enter crew member name: ")
        crew_members.append(name)
    
    elif choice == "6":
        print("Goodbye!")
        break
    
    else:
        print("Invalid option!")
```

---

## Module 7: The Secret Diary

### Core Quest: Secret Diary

```python
# The Secret Diary - Module 7

while True:
    print("\n--- SECRET DIARY ---")
    print("1. Write Entry")
    print("2. Read Diary")
    print("3. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        entry = input("Write your thoughts: ")
        with open("diary.txt", "a") as f:
            f.write(entry + "\n---\n")
        print("Entry saved!")
    
    elif choice == "2":
        try:
            with open("diary.txt", "r") as f:
                print("\n--- DIARY ENTRIES ---")
                print(f.read())
        except FileNotFoundError:
            print("No diary entries yet!")
    
    elif choice == "3":
        print("Goodbye!")
        break
    
    else:
        print("Invalid option!")
```

### Bronze: Write and Read

*(Core quest above covers Bronze)*

### Silver: Clear Diary

```python
# Silver: Secret Diary with clear option
while True:
    print("\n--- SECRET DIARY ---")
    print("1. Write Entry")
    print("2. Read Diary")
    print("3. Clear Diary")
    print("4. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        entry = input("Write your thoughts: ")
        with open("diary.txt", "a") as f:
            f.write(entry + "\n---\n")
        print("Entry saved!")
    
    elif choice == "2":
        try:
            with open("diary.txt", "r") as f:
                print(f.read())
        except FileNotFoundError:
            print("No diary entries yet!")
    
    elif choice == "3":
        confirm = input("Are you sure? This will delete everything! (yes/no): ")
        if confirm.lower() == "yes":
            with open("diary.txt", "w") as f:
                f.write("")
            print("Diary cleared!")
    
    elif choice == "4":
        print("Goodbye!")
        break
    
    else:
        print("Invalid option!")
```

### Gold: Password System

```python
# Gold: Secret Diary with password protection
PASSWORD = "python123"

entered = input("Enter diary password: ")
if entered != PASSWORD:
    print("Wrong password! Access denied.")
    exit()

while True:
    print("\n--- SECRET DIARY ---")
    print("1. Write Entry")
    print("2. Read Diary")
    print("3. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        entry = input("Write your thoughts: ")
        with open("diary.txt", "a") as f:
            f.write(entry + "\n---\n")
        print("Entry saved!")
    
    elif choice == "2":
        try:
            with open("diary.txt", "r") as f:
                print(f.read())
        except FileNotFoundError:
            print("No diary entries yet!")
    
    elif choice == "3":
        print("Goodbye!")
        break
    
    else:
        print("Invalid option!")
```

---

## Module 8: The Uncrashable Form

### Core Quest: Registration Form

```python
# The Uncrashable Form - Module 8

# Get name (always a string, no validation needed)
name = input("Enter your name: ")

# Get age (must be a positive integer)
while True:
    try:
        age = int(input("Enter your age: "))
        if age < 0:
            print("Age cannot be negative! Try again.")
            continue
        break
    except ValueError:
        print("Invalid input! Please enter a whole number for age.")

# Get hourly wage (must be a float)
while True:
    try:
        wage = float(input("Enter your hourly wage: "))
        break
    except ValueError:
        print("Invalid input! Please enter a number for the wage.")

print(f"\nWelcome {name}! You are {age} years old and earn ${wage} per hour.")
```

### Bronze: try/except for Age and Wage

*(Core quest above covers Bronze)*

### Silver: Positive Age Check

*(Core quest above includes the age < 0 check)*

### Gold: Save to File

```python
# Gold: Uncrashable Form with file saving

# Get name
name = input("Enter your name: ")

# Get age
while True:
    try:
        age = int(input("Enter your age: "))
        if age < 0:
            print("Age cannot be negative! Try again.")
            continue
        break
    except ValueError:
        print("Invalid input! Please enter a whole number for age.")

# Get wage
while True:
    try:
        wage = float(input("Enter your hourly wage: "))
        break
    except ValueError:
        print("Invalid input! Please enter a number for the wage.")

print(f"\nWelcome {name}! You are {age} years old and earn ${wage} per hour.")

# Save to file
with open("users.txt", "a") as f:
    f.write(f"{name},{age},{wage}\n")
print("Your information has been saved to users.txt!")
```

---

## Module 9: Automated Dice Roller

### Core Quest: Dice Roller

```python
# Automated Dice Roller - Module 9
import random

def roll_dice(sides, amount):
    rolls = []
    for _ in range(amount):
        rolls.append(random.randint(1, sides))
    return rolls

# Menu
num_dice = int(input("How many dice to roll? "))
num_sides = int(input("How many sides per die? "))

results = roll_dice(num_sides, num_dice)
print(f"\nYou rolled: {results}")
print(f"Total: {sum(results)}")
```

### Bronze: Basic roll_dice Function

*(Core quest above covers Bronze)*

### Silver: Critical Hit Detector

```python
# Silver: Dice roller with critical hit detection
import random

def roll_dice(sides, amount):
    rolls = []
    for _ in range(amount):
        roll = random.randint(1, sides)
        rolls.append(roll)
        if sides == 20 and roll == 20:
            print("CRITICAL HIT! 💥")
    return rolls

num_dice = int(input("How many dice to roll? "))
num_sides = int(input("How many sides per die? "))

results = roll_dice(num_sides, num_dice)
print(f"\nYou rolled: {results}")
print(f"Total: {sum(results)}")
```

### Gold: Quick Roll Presets

```python
# Gold: Dice roller with quick roll presets
import random

def roll_dice(sides, amount):
    rolls = []
    for _ in range(amount):
        rolls.append(random.randint(1, sides))
    return rolls

while True:
    print("\n--- DICE ROLLER ---")
    print("1. Custom Roll")
    print("2. Quick Roll d6")
    print("3. Quick Roll d20")
    print("4. Quick Roll d100")
    print("5. Exit")
    
    choice = input("Choose an option: ")
    
    if choice == "1":
        sides = int(input("How many sides? "))
        amount = int(input("How many dice? "))
        results = roll_dice(sides, amount)
        print(f"Results: {results}")
        print(f"Total: {sum(results)}")
    
    elif choice == "2":
        results = roll_dice(6, 1)
        print(f"d6 Roll: {results[0]}")
    
    elif choice == "3":
        results = roll_dice(20, 1)
        if results[0] == 20:
            print("CRITICAL HIT! 💥")
        print(f"d20 Roll: {results[0]}")
    
    elif choice == "4":
        results = roll_dice(100, 1)
        print(f"d100 Roll: {results[0]}")
    
    elif choice == "5":
        print("Goodbye!")
        break
    
    else:
        print("Invalid option!")
```

---

## Capstone: Final Boss Projects

### Path 1: Text-Based RPG

#### Bronze: MVP (3 rooms, choices)

```python
# Text-Based RPG - Bronze
print("Welcome to the Adventure!")
print("You are in a dark forest. Three paths lie ahead.")

path = input("Choose left, right, or straight: ").lower()

if path == "left":
    print("You find a shiny sword! You feel stronger.")
elif path == "right":
    print("A goblin blocks your way! You run back safely.")
elif path == "straight":
    print("You reach a peaceful village. You win!")
else:
    print("You stand still and get lost. Game Over!")
```

#### Silver: Inventory + Combat + Randomness

```python
# Text-Based RPG - Silver
import random

player_hp = 30
inventory = []

print("Welcome to the RPG Adventure!")
print("You are in a dark forest.")

# Room 1
choice = input("Path ahead splits left/right. Choose: ").lower()
if choice == "left":
    print("You found a healing potion!")
    inventory.append("Healing Potion")
    player_hp += 10
else:
    print("Nothing here.")

# Room 2 - Combat
print("\nA wild goblin appears!")
goblin_hp = 15

while player_hp > 0 and goblin_hp > 0:
    action = input("Attack or Run? (a/r): ").lower()
    if action == "a":
        damage = random.randint(5, 10)
        goblin_hp -= damage
        print(f"You hit the goblin for {damage} damage!")
        if goblin_hp > 0:
            goblin_damage = random.randint(3, 8)
            player_hp -= goblin_damage
            print(f"The goblin hits you for {goblin_damage} damage!")
    else:
        print("You escaped!")
        break

if player_hp <= 0:
    print("You were defeated! Game Over.")
elif goblin_hp <= 0:
    print("You defeated the goblin! You win!")
```

#### Gold: Save/Load + Classes + Multiple Endings

```python
# Text-Based RPG - Gold (simplified example)
import random
import os

class Player:
    def __init__(self, name):
        self.name = name
        self.hp = 30
        self.inventory = []

    def save(self):
        with open("savegame.txt", "w") as f:
            f.write(f"{self.name},{self.hp},{','.join(self.inventory)}\n")

    @staticmethod
    def load():
        if not os.path.exists("savegame.txt"):
            return None
        with open("savegame.txt", "r") as f:
            data = f.read().strip().split(",")
        p = Player(data[0])
        p.hp = int(data[1])
        p.inventory = data[2:] if data[2] else []
        return p

# ... rest of game with save/load and multiple endings based on inventory items
```

---

### Path 2: Personal Finance Tracker

#### Bronze: MVP (add expense, view total, list)

```python
# Personal Finance Tracker - Bronze
transactions = []

while True:
    print("\n--- FINANCE TRACKER ---")
    print("1. Add Expense")
    print("2. View Total")
    print("3. Exit")
    
    choice = input("Choose: ")
    
    if choice == "1":
        amount = float(input("Amount: "))
        category = input("Category: ")
        transactions.append({"amount": amount, "category": category})
    
    elif choice == "2":
        total = sum(t["amount"] for t in transactions)
        print(f"Total spent: ${total:.2f}")
    
    elif choice == "3":
        break
```

#### Silver: Categorization + Persistence + Validation

```python
# Personal Finance Tracker - Silver
import os

expenses = {}
FILENAME = "expenses.txt"

# Load existing data
if os.path.exists(FILENAME):
    with open(FILENAME, "r") as f:
        for line in f:
            cat, amt = line.strip().split(",")
            expenses[cat] = expenses.get(cat, 0) + float(amt)

while True:
    print("\n--- FINANCE TRACKER ---")
    print("1. Add Expense")
    print("2. View by Category")
    print("3. Exit")
    
    choice = input("Choose: ")
    
    if choice == "1":
        category = input("Category: ")
        while True:
            try:
                amount = float(input("Amount: "))
                break
            except ValueError:
                print("Enter a valid number!")
        expenses[category] = expenses.get(category, 0) + amount
        
        with open(FILENAME, "a") as f:
            f.write(f"{category},{amount}\n")
    
    elif choice == "2":
        total = 0
        for cat, amt in expenses.items():
            print(f"{cat}: ${amt:.2f}")
            total += amt
        print(f"Total: ${total:.2f}")
    
    elif choice == "3":
        break
```

#### Gold: Budgeting + Reports + datetime

```python
# Personal Finance Tracker - Gold
import os
from datetime import datetime

expenses = {}
FILENAME = "finance.txt"

if os.path.exists(FILENAME):
    with open(FILENAME, "r") as f:
        for line in f:
            parts = line.strip().split(",")
            if len(parts) == 3:
                cat, amt, date = parts
                expenses.setdefault(cat, []).append((float(amt), date))

budget = float(input("Set your monthly budget: $"))

while True:
    print("\n--- FINANCE TRACKER ---")
    print("1. Add Expense")
    print("2. View Report")
    print("3. Exit")
    
    choice = input("Choose: ")
    
    if choice == "1":
        category = input("Category: ")
        while True:
            try:
                amount = float(input("Amount: "))
                break
            except ValueError:
                print("Enter a valid number!")
        date = datetime.now().strftime("%Y-%m-%d")
        expenses.setdefault(category, []).append((amount, date))
        
        with open(FILENAME, "a") as f:
            f.write(f"{category},{amount},{date}\n")
    
    elif choice == "2":
        total = 0
        for cat, items in expenses.items():
            cat_total = sum(i[0] for i in items)
            print(f"{cat}: ${cat_total:.2f}")
            total += cat_total
        
        print(f"\nTotal Spent: ${total:.2f}")
        print(f"Budget: ${budget:.2f}")
        if total > budget:
            print("⚠️ You have exceeded your budget!")
        else:
            print(f"Remaining: ${budget - total:.2f}")
    
    elif choice == "3":
        break
```

---

### Path 3: Weather Dashboard

#### Bronze: MVP (current weather via API)

```python
# Weather Dashboard - Bronze
import requests

city = input("Enter city name: ")
api_key = "YOUR_API_KEY_HERE"  # Student needs OpenWeatherMap API key
url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric"

response = requests.get(url)
if response.status_code == 200:
    data = response.json()
    temp = data["main"]["temp"]
    desc = data["weather"][0]["description"]
    print(f"Weather in {city}: {temp}°C, {desc}")
else:
    print("City not found!")
```

#### Silver: Extended Forecast + Units + Error Handling

```python
# Weather Dashboard - Silver
import requests

api_key = "YOUR_API_KEY_HERE"
city = input("Enter city name: ")
unit = input("Celsius or Fahrenheit? (c/f): ").lower()
units = "metric" if unit == "c" else "imperial"

url = f"http://api.openweathermap.org/data/2.5/forecast?q={city}&appid={api_key}&units={units}"

try:
    response = requests.get(url)
    if response.status_code == 200:
        data = response.json()
        print(f"\n3-Day Forecast for {city}:")
        for i in range(0, 40, 8):  # Every 8 entries = 1 day
            entry = data["list"][i]
            date = entry["dt_txt"].split(" ")[0]
            temp = entry["main"]["temp"]
            desc = entry["weather"][0]["description"]
            print(f"{date}: {temp}°{unit.upper()}, {desc}")
    else:
        print("City not found or API error!")
except Exception as e:
    print(f"Error: {e}")
```

#### Gold: Favorite Cities + Alerts + ASCII Dashboard

```python
# Weather Dashboard - Gold
import requests
import os

api_key = "YOUR_API_KEY_HERE"
FAV_FILE = "favorites.txt"

def load_favorites():
    if os.path.exists(FAV_FILE):
        with open(FAV_FILE, "r") as f:
            return [line.strip() for line in f if line.strip()]
    return []

def save_favorite(city):
    with open(FAV_FILE, "a") as f:
        f.write(city + "\n")

def get_weather(city, units="metric"):
    url = f"http://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units={units}"
    response = requests.get(url)
    if response.status_code == 200:
        return response.json()
    return None

favorites = load_favorites()

print("=== WEATHER DASHBOARD ===")
for city in favorites:
    data = get_weather(city)
    if data:
        temp = data["main"]["temp"]
        desc = data["weather"][0]["description"]
        alert = ""
        if "rain" in desc.lower() or "storm" in desc.lower():
            alert = " ⚠️ Bring an umbrella!"
        print(f"{city}: {temp}°C, {desc}{alert}")
    else:
        print(f"{city}: Data unavailable")
```

---

## 📝 Grading Rubric (for Capstone)

| Criteria | Excellent (A) | Good (B) | Needs Improvement (C) |
|----------|--------------|----------|----------------------|
| **Functionality** | Runs without crashes, all features work | Runs with minor bugs | Major bugs or incomplete |
| **Readability** | Clear variables, helpful comments | Mostly clear, some comments | Confusing, few/no comments |
| **Logic** | Efficient, no repetition | Some redundancy | Very repetitive or illogical |
| **Creativity** | Unique twists, extra features | Some original elements | Follows template exactly |

---

## 🎓 Completion Checklist for Teachers

Use this to track each student's progress:

- [ ] Module 1: Digital Greeting Card
- [ ] Module 2: Mad Libs Generator
- [ ] Module 3: The Mystery Door
- [ ] Module 4: Number Guessing Game
- [ ] Module 5: The Super Calculator
- [ ] Module 6: Galactic Inventory
- [ ] Module 7: The Secret Diary
- [ ] Module 8: The Uncrashable Form
- [ ] Module 9: Automated Dice Roller
- [ ] Capstone: One path completed (Bronze/Silver/Gold)

**Student Name:** ____________________  
**Date Completed:** ____________________  
**Teacher Signature:** ____________________

---

> **🤖 PyBot says:** *"Great job, Teacher! You're doing an amazing job guiding these new coders. Remember: every error message is just a hint in disguise!"*