# 🛡️ Module 8: The Safety Net
![The Safety Net](Images/Python_Quest_Images/08_Module_8_The_Safety_Net.jpg)
**Quest 8: Deflecting the Red Text**

You've probably seen it by now: the scary red text that appears when your program crashes. This is called an **Exception**. Up until now, we've tried to avoid errors by writing "perfect" code, but in the real world, users do unpredictable things. Instead of trying to avoid errors, we learn to **catch** them.

---

## 🤖 PyBot's Tip
*(PyBot is wearing a giant, oversized safety helmet and holding a translucent blue energy shield. He is intentionally letting a small, harmless error-spark hit the shield, which absorbs the impact with a 'ping!')*

**PyBot says:** *"A crash is just the computer saying 'I don't know how to handle this!' By using a safety net, we can tell the computer: 'If this happens, don't panic—just do this other thing instead!'"*

---

## 1. The `try` and `except` Block
The `try` block lets you "test" a piece of code. If an error occurs, Python immediately jumps to the `except` block instead of crashing the program.

```python
try:
    number = int(input("Enter a number: "))
    print(f"You entered {number}")
except ValueError:
    print("That's not a number! Please use digits only.")
```
- **`ValueError`**: This is a specific type of error that happens when you try to convert something (like the word "Apple") into an integer.

---

## 2. Handling Multiple Errors
You can have multiple `except` blocks to handle different types of problems differently.

```python
try:
    # Some risky code
    result = 10 / int(input("Divide 10 by: "))
except ValueError:
    print("Error: You must enter a number!")
except ZeroDivisionError:
    print("Error: You can't divide by zero!")
except Exception as e:
    print(f"An unexpected error occurred: {e}")
```
- **`Exception as e`**: This is a "catch-all" that captures any error you didn't specifically plan for.

---

## 3. The `finally` Block
The `finally` block runs **no matter what**, regardless of whether an error happened or not. It's perfect for "cleanup" tasks, like closing a file.

```python
try:
    f = open("data.txt", "r")
    # read file...
except FileNotFoundError:
    print("File not found!")
finally:
    print("Closing the system...")
    # This runs even if the file wasn't found!
```

---

## 🎨 The Fun Exercise: The Uncrashable Form

**Your Quest:** Create a user registration form that is completely immune to crashing, no matter what the user types.

### The Goal:
1. Create a program that asks for three pieces of information:
    - **Name** (String)
    - **Age** (Integer)
    - **Hourly Wage** (Float)
2. Use a `while` loop for each input. If the user enters the wrong type (e.g., letters for age), use `try/except` to catch the error and ask them to try again without crashing the program.
3. Once all data is collected, print a summary: *"Welcome [Name]! You are [Age] years old and earn $[Wage] per hour."*

### 🚀 Level Up Challenges:
- **Bronze:** Successfully use `try/except` to ensure Age and Wage are numbers.
- **Silver:** Add a check to ensure Age is a positive number (e.g., if `age < 0`, raise a custom error or print a warning).
- **Gold:** Save the successfully registered user's data to a `users.txt` file (combining what you learned in Module 7!).

---

## ✅ Checklist for Completion
- [ ] I understand how `try` and `except` prevent programs from crashing.
- [ ] I can identify common errors like `ValueError` and `ZeroDivisionError`.
- [ ] I know when to use a `finally` block for cleanup.
- [ ] I can use a `while` loop with `try/except` to force valid user input.
- [ ] I completed the Uncrashable Form quest.
