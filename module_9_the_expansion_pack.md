# 📦 Module 9: The Expansion Pack
![The Expansion Pack](Images/Python_Quest_Images/09_Module_9_The_Expansion_Pack.jpg)
**Quest 9: Using the Power of Others**

You've learned how to build your own tools, but the best part about Python is that millions of other programmers have already built incredible tools for you to use. These are called **Modules**.

---

## 🤖 PyBot's Tip
*(PyBot is standing in a high-tech warehouse. He is picking up various "Expansion Packs"—small glowing cubes that, when plugged into his head, suddenly give him new abilities, like speaking a new language or calculating the distance to Mars!)*

**PyBot says:** *"Why build a whole engine from scratch when you can just download a professional one? Modules are like 'Plugins' for your brain!"*

---

## 1. Using Built-in Modules
Python comes with a "Standard Library"—a set of modules that are already installed. You use the `import` keyword to use them.

### Common Built-in Modules:
- `random`: For generating random numbers or picking random items.
- `math`: For advanced math (square roots, pi, etc.).
- `datetime`: For working with dates and times.

```python
import random
import math

print(random.randint(1, 100)) # Random number between 1 and 100
print(math.sqrt(16))          # Square root of 16 (4.0)
```

---

## 2. Installing External Packages with `pip`
Some modules aren't built-in. They are created by the community and hosted on a place called **PyPI** (Python Package Index). To install them, we use a tool called `pip` in the terminal.

> **🤖 PyBot says:** *"Hold your circuits, Human! Before you run `pip install`, let's set up a **Virtual Environment** first. Think of it as a protective forcefield for your project—it keeps all your expansion packs in one safe place so they don't mess up your operating system's brain! Run this in your terminal before installing anything:*
>
> ```
> python -m venv .venv
> ```
>
> *Then activate it (on Windows: `.venv\Scripts\activate`, on Mac/Linux: `source .venv/bin/activate`). Now your `pip install` spells are safely contained!"*

**How to install a package:**
Open your terminal (at the bottom of VS Code) and type:
`pip install requests`

Once installed, you can `import` it just like a built-in module!

---

## 3. Aliasing Modules
If a module name is too long, you can give it a nickname using the `as` keyword.

```python
import datetime as dt
print(dt.datetime.now()) # Much shorter than typing datetime.datetime.now()
```

---

## 🎨 The Fun Exercise: Automated Dice Roller

**Your Quest:** Create a professional dice rolling tool for tabletop gamers.

### The Goal:
1. Import the `random` module.
2. Create a function `roll_dice(sides, amount)` that:
    - Rolls a dice with the specified number of `sides` (e.g., 6, 20, 100).
    - Does this for the specified `amount` of dice.
    - Returns a list of all the rolls.
3. Create a menu that lets the user:
    - Choose how many dice to roll.
    - Choose how many sides each die has.
    - See the individual results and the total sum.

### 🚀 Level Up Challenges:
- **Bronze:** Successfully implement the `roll_dice` function and print the results.
- **Silver:** Add a "Critical Hit" detector: If a 20-sided die (d20) rolls a 20, print "CRITICAL HIT! 💥" in all caps.
- **Gold:** Create a "Quick Roll" menu with presets: "Roll d6" (Standard), "Roll d20" (RPG), and "Roll d100" (Chaos).

---

## ✅ Checklist for Completion
- [ ] I can import and use built-in modules like `random` and `math`.
- [ ] I know how to use `pip` to install external packages.
- [ ] I understand the purpose of module aliasing (`import ... as ...`).
- [ ] I can use functions from a module to add new capabilities to my code.
- [ ] I completed the Automated Dice Roller quest.
