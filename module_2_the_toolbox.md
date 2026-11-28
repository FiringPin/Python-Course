# 🧰 Module 2: The Toolbox
![The Toolbox](Images/Python_Quest_Images/02_Module_2_The_Toolbox.jpg)
**Quest 2: Collecting Your Gear**

You've made the computer speak, but right now, it has a very short memory. It can print things, but it can't *remember* them. In this module, we're going to give your programs a memory using **Variables**.

---

## 🤖 PyBot's Tip
*(PyBot is now holding a small, brightly colored cardboard box with a label that says "My Secret Number" on it.)*

**PyBot says:** *"Imagine a variable is just a box. You put something inside it, put a label on the outside, and whenever you need that item, you just call out the label!"*

---

## 1. What is a Variable?
A variable is a name that refers to a value. Instead of typing the same piece of text or number over and over, you store it in a variable.

### Example:
```python
player_name = "Zelda"
player_score = 100

print(player_name) # This prints "Zelda"
print(player_score) # This prints 100
```

### 📜 The Rules of Naming:
- Use lowercase letters and underscores (e.g., `user_age`, `high_score`). This is called **snake_case**.
- Names cannot start with a number.
- Don't use spaces! (Use `_` instead).

---

## 2. The Different Types of "Stuff" (Data Types)
Python needs to know what *kind* of data is in the box so it knows what it can do with it.

| Type | Name | What it is | Example |
| :--- | :--- | :--- | :--- |
| **String** | `str` | Text wrapped in quotes | `"Hello"`, `"Python123"` |
| **Integer** | `int` | Whole numbers (no decimals) | `42`, `-7`, `0` |
| **Float** | `float` | Decimal numbers | `3.14`, `19.99`, `-0.5` |
| **Boolean** | `bool` | True or False | `True`, `False` |

---

## 3. Making it Interactive: `input()`
The `input()` function allows the user to type something into the program. It always returns the information as a **String**.

```python
name = input("What is your name? ")
print("Nice to meet you, " + name + "!")
```

### ⚠️ The "Number Trap"
Since `input()` always gives you a string, you can't do math with it immediately. 
**Wrong:** `age = input("Age? ")` $\rightarrow$ `print(age + 1)` (This will crash!)
**Right:** `age = int(input("Age? "))` $\rightarrow$ `print(age + 1)` (This converts the string to an integer first!)

---

## 🎨 The Fun Exercise: Mad Libs Generator

**Your Quest:** Create a "Mad Libs" game. The program should ask the user for several different types of words and then plug them into a funny story.

### The Goal:
1. Ask the user for at least 5 different words (e.g., a name, an adjective, a place, a verb, and a food).
2. Store each answer in a descriptive variable (e.g., `user_food = input(...)`).
3. Print out a story that incorporates all these variables.

### Example Story Template:
*"One day, [Name] decided to visit [Place]. It was a very [Adjective] day. Suddenly, they saw a giant [Food] and decided to [Verb] as fast as they could!"*

### 🚀 Level Up Challenges:
- **Bronze:** Create a 3-sentence story.
- **Silver:** Add a number input (e.g., "How many [Food]s did you see?") and ensure it's handled as an `int`.
- **Gold:** Create two different story paths based on whether the user's name is "PyBot" or someone else!

---

## ✅ Checklist for Completion
- [ ] I understand what a variable is.
- [ ] I can tell the difference between an `int`, `float`, and `str`.
- [ ] I successfully used `input()` to get data from a user.
- [ ] I completed the Mad Libs Generator.
