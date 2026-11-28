# 📚 Module 7: The Archive
![The Archive](Images/Python_Quest_Images/07_Module_7_The_Archive.jpg)
**Quest 7: Permanent Memories**

Until now, every time you stopped your program, all your data vanished. If you built a high-score list, it disappeared the moment the computer turned off. To fix this, we need to learn how to save data to the hard drive using **File I/O (Input/Output)**.

---

## 🤖 PyBot's Tip
*(PyBot is standing in a massive, floating library. He is holding a small, glowing crystal that contains a scroll of data, and he's sliding it into a giant stone archive slot.)*

**PyBot says:** *"Variables are like a whiteboard—easy to write on, but easy to erase. Files are like stone tablets—once you carve the data in, it stays there forever, even if you turn off the power!"*

---

## 1. Opening and Closing Files
To work with a file, you must first `open()` it. There are different "modes" for opening files:
- `'r'` (Read): Open the file to read its content. (Default)
- `'w'` (Write): Open the file to write content. **Warning: This overwrites everything already in the file!**
- `'a'` (Append): Open the file to add new content to the end without erasing the old stuff.

### The Old Way (Dangerous):
```python
f = open("save.txt", "w")
f.write("Hello World")
f.close() # You MUST close it or the data might not be saved!
```

---

## 2. The `with` Statement (The Modern Way)
To avoid forgetting to close files, Python provides the `with` statement. It automatically closes the file for you, even if the program crashes.

```python
with open("save.txt", "w") as f:
    f.write("This is much safer!")
# File closes automatically here!
```

---

## 3. Reading Files
You can read a file in a few different ways:
- `.read()`: Reads the entire file as one giant string.
- `.readline()`: Reads just one line at a time.
- `for line in f:`: The best way! It loops through the file line by line.

```python
with open("save.txt", "r") as f:
    for line in f:
        print(line.strip()) # .strip() removes the extra newline character \n
```

---

## 🎨 The Fun Exercise: The Secret Diary

**Your Quest:** Create a digital diary where the user can write their thoughts and read them back later.

### The Goal:
1. Create a menu with two options: "Write Entry" and "Read Diary".
2. **Write Entry:** Ask the user for a thought and append it to a file called `diary.txt` (use `'a'` mode). Add a timestamp or a line break between entries.
3. **Read Diary:** Open `diary.txt` in `'r'` mode and print every line to the screen.
4. Wrap everything in a `while` loop so the user can keep using the diary until they type "exit".

### 🚀 Level Up Challenges:
- **Bronze:** Successfully implement writing to and reading from `diary.txt`.
- **Silver:** Add a "Clear Diary" option that wipes the file clean (use `'w'` mode).
- **Gold:** Implement a simple password system. Ask for a password at the start; if it's wrong, the user can't access the diary!

---

## ✅ Checklist for Completion
- [ ] I understand the difference between Read, Write, and Append modes.
- [ ] I can use the `with open(...) as f:` syntax.
- [ ] I know how to read a file line by line using a loop.
- [ ] I understand why `.strip()` is used when reading files.
- [ ] I completed the Secret Diary quest.
