# 🏛️ Module 6: The Vault
![The Vault](Images/Python_Quest_Images/06_Module_6_The_Vault.jpg)
**Quest 6: Organizing Your Loot**

In a real adventure, you don't just find one item; you find hundreds! If you created a variable for every single item (`item1`, `item2`, `item3`), your code would become a nightmare. To solve this, Python gives us **Collections**.

---

## 🤖 PyBot's Tip
*(PyBot is standing in front of a giant futuristic vault. He is organizing items into different containers: a long conveyor belt for lists and a set of labeled drawers for dictionaries.)*

**PyBot says:** *"Think of collections as different types of containers. Some are like lines of people, and others are like address books. Choosing the right container makes your code much cleaner!"*

---

## 1. Lists: The Ordered Sequence
A **List** is an ordered collection of items. You can add, remove, and change items.

```python
inventory = ["Sword", "Shield", "Health Potion"]

print(inventory[0]) # "Sword" (Python starts counting at 0!)
inventory.append("Map") # Adds "Map" to the end
inventory[1] = "Steel Shield" # Changes "Shield" to "Steel Shield"
```

---

## 2. Dictionaries: The Labeled Drawers
A **Dictionary** stores data in **Key-Value pairs**. Instead of using a number (index) to find something, you use a unique key (like a label).

```python
player_stats = {
    "name": "PyHero",
    "level": 5,
    "health": 100,
    "class": "Wizard"
}

print(player_stats["name"]) # "PyHero"
player_stats["level"] = 6 # Level up!
```

---

## 3. Tuples and Sets: The Specialists
- **Tuples:** Like lists, but they **cannot be changed** after they are created. Used for things that should stay constant (e.g., `coordinates = (10, 20)`).
- **Sets:** A collection of **unique** items. No duplicates allowed! Great for tracking things like "Visited Locations."

---

## 🎨 The Fun Exercise: Galactic Inventory

**Your Quest:** Create a system to manage the loot on a spaceship.

### The Goal:
1. Create a dictionary called `spaceship` where the keys are item names and the values are the quantity of those items (e.g., `{"Fuel": 100, "Oxygen": 50}`).
2. Create a list called `crew_members` with a few names.
3. Build a menu that allows the user to:
    - **Add Item:** Add a new item or increase the quantity of an existing one in the dictionary.
    - **Remove Item:** Decrease the quantity or remove an item entirely.
    - **Check Inventory:** Print all items and their quantities.
    - **Add Crew:** Add a new person to the `crew_members` list.

### 🚀 Level Up Challenges:
- **Bronze:** Successfully implement the dictionary and list with basic add/remove functions.
- **Silver:** Add a "Search" feature: Let the user type an item name and tell them if it's in the vault and how many there are.
- **Gold:** Implement a "Trade" system: Let the user trade 10 of one item for 1 of another (e.g., trade 10 "Scrap Metal" for 1 "Engine Part").

---

## ✅ Checklist for Completion
- [ ] I can create and modify a List using `.append()` and indexing.
- [ ] I understand how Key-Value pairs work in a Dictionary.
- [ ] I know when to use a Tuple instead of a List.
- [ ] I can use a Set to store unique values.
- [ ] I completed the Galactic Inventory quest.
