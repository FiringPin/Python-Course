# 🔄 Module 4: The Time Loop
![The Time Loop](Images/Python_Quest_Images/04_Module_4_The_Time_Loop.jpg)
**Quest 4: Mastering Repetition**

Imagine you had to print "I will not talk in class" 1,000 times. You could write 1,000 `print()` statements, but that would be exhausting. In programming, when we want to repeat a task, we use **Loops**.

---

## 🤖 PyBot's Tip
*(PyBot is running around a circular track, chasing its own tail, looking very dizzy but happy!)*

**PyBot says:** *"Loops are like a playlist on repeat! You tell Python 'Do this while the music is playing' or 'Do this exactly 10 times,' and it handles the hard work for you!"*

---

## 1. The `while` Loop: "Until it's True"
A `while` loop keeps running as long as a certain condition is **True**. It's perfect when you don't know exactly how many times you'll need to repeat.

```python
energy = 3
while energy > 0:
    print("PyBot is dancing! 💃")
    energy = energy - 1  # This is crucial!
print("PyBot is tired. Time for a nap.")
```
**⚠️ The Infinite Loop Warning:** If you forget to change the variable (like `energy = energy - 1`), the condition will *always* be true, and your program will run forever! (If this happens, press `Ctrl + C` to stop it).

---

## 2. The `for` Loop: "The Precise Count"
A `for` loop is used when you know exactly how many times you want to repeat, or when you want to go through a list of items. We often use it with the `range()` function.

```python
for i in range(5):
    print(f"Loop number {i + 1}")
```
- `range(5)` creates a sequence of numbers from 0 to 4.
- `i` is a temporary variable that changes every time the loop runs.

---

## 3. Loop Controls: `break` and `continue`
Sometimes you need to change the plan while the loop is running.

- **`break`**: Stops the loop immediately and jumps out.
- **`continue`**: Skips the rest of the current turn and jumps back to the start of the loop.

```python
for num in range(1, 10):
    if num == 5:
        break # Stop everything when we hit 5!
    print(num)
```

---

## 🎨 The Fun Exercise: Number Guessing Game

**Your Quest:** Create a game where the computer picks a secret number and the user has to guess it.

### The Goal:
1. Import the `random` module: `import random`.
2. Generate a secret number: `secret = random.randint(1, 20)`.
3. Use a `while` loop to let the user guess repeatedly until they get it right.
4. Provide hints: "Too high!" or "Too low!" after each guess.
5. When they win, print a celebratory message.

### 🚀 Level Up Challenges:
- **Bronze:** Create a basic game where the loop runs until the user guesses correctly.
- **Silver:** Limit the user to 5 attempts. If they run out, the game is over and the secret number is revealed.
- **Gold:** Keep track of the number of attempts and tell the user how many tries it took them to win.

---

## ✅ Checklist for Completion
- [ ] I understand the difference between `while` and `for` loops.
- [ ] I know how to use `range()` to control a loop.
- [ ] I understand how to avoid an infinite loop.
- [ ] I can use `break` and `continue` to control loop flow.
- [ ] I completed the Number Guessing Game quest.
