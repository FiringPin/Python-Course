# 🏆 The Final Boss: Capstone Projects
![Final Boss Capstone](Images/Python_Quest_Images/10_Final_Boss_Capstone.jpg)

You've reached the end of the quest! To earn your "Python Master" badge, you must complete one of the following projects. Each project has three tiers of completion.

---

## 🏰 Path 1: The Text-Based RPG
*Build a world where the user is the hero.*

### 🥉 Bronze (The MVP)
- A story that progresses based on `input()` choices.
- Use of `if/elif/else` to handle different plot paths.
- At least three different "rooms" or "scenes."

### 🥈 Silver (The Adventurer)
- **Inventory System:** Use a `list` or `dictionary` to track items the player picks up.
- **Combat System:** A simple loop where the player and a monster take turns attacking until one's health reaches 0.
- **Randomness:** Use the `random` module to determine if an attack hits or misses.

### 🥇 Gold (The Legend)
- **Save/Load System:** Use File I/O to save the player's progress and inventory to a `.txt` file.
- **Complex Classes:** Organize the game using functions or basic classes for the Player and Enemies.
- **Multiple Endings:** A story that changes significantly based on the items collected.

---

## 💰 Path 2: Personal Finance Tracker
*Build a tool that helps people manage their money.*

### 🥉 Bronze (The MVP)
- Ability to add an expense (amount and category) via `input()`.
- A way to view the total spent so far in the session.
- Use of a `list` to store transactions.

### 🥈 Silver (The Accountant)
- **Categorization:** Use a `dictionary` to track spending by category (e.g., Food: $50, Rent: $500).
- **Data Persistence:** Save expenses to a file so they aren't lost when the program closes.
- **Input Validation:** Use `try/except` to ensure the user enters numbers for the amount.

### 🥇 Gold (The CFO)
- **Budgeting:** Allow the user to set a monthly budget and warn them when they exceed it.
- **Reports:** Generate a summary report (e.g., "You spent 40% of your money on Food").
- **Date Tracking:** Use the `datetime` module to timestamp every transaction.

---

## ☁️ Path 3: Weather Dashboard
*Build a tool that connects your computer to the real world.*

### 🥉 Bronze (The MVP)
- User inputs a city name.
- The program fetches the current temperature and weather description using a free API (like OpenWeatherMap).
- Displays the result in a clean, readable format.

### 🥈 Silver (The Meteorologist)
- **Extended Forecast:** Fetch a 3-day forecast instead of just the current weather.
- **Unit Conversion:** Allow the user to toggle between Celsius and Fahrenheit.
- **Error Handling:** Handle cases where the city name is misspelled or the API is offline.

### 🥇 Gold (The Architect)
- **Multiple Cities:** Allow the user to save a list of "Favorite Cities" in a file and fetch weather for all of them at once.
- **Weather Alerts:** Alert the user if the weather is "Rainy" or "Stormy" so they remember an umbrella.
- **Custom Formatting:** Create a "Dashboard" layout using ASCII art to make the weather report look like a real app.

---

## 📝 Submission Rubric
Regardless of the path chosen, your project will be graded on:
1. **Functionality:** Does the code run without crashing?
2. **Readability:** Are variables named clearly? Are there comments?
3. **Logic:** Is the code efficient, or are there unnecessary repetitions?
4. **Creativity:** Did you add a unique twist or "extra" feature?
