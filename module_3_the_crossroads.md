# 🛣️ Module 3: The Crossroads
![The Crossroads](Images/Python_Quest_Images/03_Module_3_The_Crossroads.jpg)
**Quest 3: Making Decisions**

Up until now, your programs have been like a train on a track—they only go in one direction. But real programs need to make choices. Today, we learn how to give your code a "brain" using **Conditionals**.

---

## 🤖 PyBot's Tip
*(PyBot is standing at a fork in the road. One path leads to a pile of gold, and the other leads to a sleeping dragon. PyBot is holding a sign that says "STOP! Check your map first!")*

**PyBot says:** *"Conditionals are like 'If-Then' rules. IF the road is blocked, THEN we take a detour. If the dragon is awake, THEN we run away!"*

---

## 1. The `if` Statement
The `if` statement is the most basic way to make a decision. If the condition inside the parentheses is **True**, the code inside the block runs.

```python
age = 18
if age >= 18:
    print("You are old enough to enter the quest!")
```
**Crucial Note:** See that space before the `print`? That's called **Indentation**. In Python, indentation is mandatory. It tells Python: *"This code belongs inside the 'if' block."*

---

## 2. The `else` and `elif` Statements
What if the `if` condition is False? We use `else` to provide a backup plan, and `elif` (short for "else if") to check for other specific options.

```python
score = 85

if score >= 90:
    print("Rank: S-Tier!")
elif score >= 80:
    print("Rank: A-Tier!")
else:
    print("Rank: Keep practicing!")
```

---

## 3. Comparison Operators
To make decisions, we need to compare values. Here are your tools:

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| `==` | Equal to | `5 == 5` (True) |
| `!=` | Not equal to | `5 != 3` (True) |
| `>` | Greater than | `10 > 2` (True) |
| `<` | Less than | `2 < 10` (True) |
| `>=` | Greater than or equal | `18 >= 18` (True) |
| `<=` | Less than or equal | `10 <= 5` (False) |

---

## 🎨 The Fun Exercise: The Mystery Door

**Your Quest:** Create a text-adventure game where the player must choose between three mysterious doors.

### The Goal:
1. Use `input()` to ask the player: "Which door do you choose? (Red, Blue, or Green)".
2. Use `if`, `elif`, and `else` to create different outcomes:
   - **Red Door:** They find a treasure chest! (Win!)
   - **Blue Door:** They walk into a room of sleepy dragons. (Be quiet!)
   - **Green Door:** They fall into a pit of slime. (Game Over!)
   - **Any other input:** Tell them that door doesn't exist.

### 🚀 Level Up Challenges:
- **Bronze:** Successfully implement the three doors and the "invalid" option.
- **Silver:** Add a "Luck" factor. Use the `random` module to decide if they actually get the treasure in the Red Door or if it's a trap!
- **Gold:** Add a second layer of choices. If they enter the Blue Door, ask them: "Do you try to sneak past the dragons or wake them up?"

---

## ✅ Checklist for Completion
- [ ] I understand how `if`, `elif`, and `else` work.
- [ ] I can use comparison operators like `==` and `!=`.
- [ ] I know why indentation is important in Python.
- [ ] I completed The Mystery Door quest.
