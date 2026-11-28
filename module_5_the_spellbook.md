# 📖 Module 5: The Spellbook
![The Spellbook](Images/Python_Quest_Images/05_Module_5_The_Spellbook.jpg)
**Quest 5: Creating Your Own Commands**

Imagine if every time you wanted PyBot to make toast, you had to explain: "Go to the kitchen, put bread in the toaster, press the lever, wait two minutes..." That's a lot of work! Instead, you can create a "Spell" (a Function) called `make_toast()` and just call that one command.

---

## 🤖 PyBot's Tip
*(PyBot is wearing a wizard's hat and holding a glowing staff. He is casting a spell that turns a pile of scrap metal into a shiny robot dog!)*

**PyBot says:** *"Functions are like magic spells. You define them once, and then you can cast them whenever you want, anywhere in your program!"*

---

## 1. Defining a Function (`def`)
To create a function, we use the `def` keyword.

```python
def say_hello():
    print("Hello from the Spellbook!")
    print("PyBot is ready to help!")

# Calling the function (casting the spell)
say_hello()
```
- **Defining** the function is like writing the spell in your book. Nothing happens until you actually **call** it.

---

## 2. Arguments: Giving the Spell Data
Some spells need extra information to work. We pass this information inside the parentheses as **arguments**.

```python
def greet_user(name):
    print("Hello, " + name + "! Welcome to the quest.")

greet_user("Alice") # Prints: Hello, Alice!
greet_user("Bob")   # Prints: Hello, Bob!
```

---

## 3. Return Values: Getting Something Back
A function can do work and then **hand back** a result using the `return` keyword.

```python
def add_numbers(a, b):
    return a + b

result = add_numbers(5, 10)
print(result) # Prints 15
```
**Important:** Once a function hits a `return` statement, it stops immediately. Any code written *after* the return inside that function will be ignored.

---

## 4. Scope: The "Invisible Wall"
Variables created *inside* a function are called **Local Variables**. They only exist within that function. If you try to use them outside, Python will be confused.

```python
def my_spell():
    secret_word = "Abracadabra" # Local variable

my_spell()
print(secret_word) # ERROR! Python doesn't know what secret_word is out here.
```

---

## 🎨 The Fun Exercise: The Super Calculator

**Your Quest:** Build a calculator that doesn't just add numbers, but has specific "spells" for different operations.

### The Goal:
1. Create four separate functions: `add(a, b)`, `subtract(a, b)`, `multiply(a, b)`, and `divide(a, b)`.
2. Each function should `return` the result of the operation.
3. Create a main loop that:
    - Asks the user for two numbers.
    - Asks the user which operation they want to perform (+, -, *, /).
    - Calls the correct function and prints the result.

### 🚀 Level Up Challenges:
- **Bronze:** Implement the four basic functions and a way to call them.
- **Silver:** Add a "Power" function that calculates $a^b$ (using the `**` operator).
- **Gold:** Add a "Safety Check" to the `divide` function: If the user tries to divide by 0, return a message saying "Error: Division by zero is forbidden magic!"

---

## ✅ Checklist for Completion
- [ ] I can define a function using `def`.
- [ ] I understand how to pass arguments into a function.
- [ ] I know the difference between `print()` and `return` inside a function.
- [ ] I understand the concept of Local vs Global scope.
- [ ] I completed the Super Calculator quest.
