# ✨ Daily Vibe Check

A simple mood-tracking desktop app built with Python + Tkinter + SQLite.

## How to Run

```bash
python vibe_check.py
```

Requires Python 3.8+. No extra packages — everything used (`tkinter`, `sqlite3`, `csv`) is built into Python.

A `vibes.db` file is created automatically in the same folder on first run. Your moods are saved there and persist between sessions.

## Features

- Pick your mood from a dropdown (combobox)
- Add an optional note
- **Log Mood** saves the entry to a local SQLite database
- **View Log** shows your last 5 entries pulled from the database
- **Affirmation** gives you a random encouraging message

## Project Criteria

| 1 | App UI | Tkinter window with styled labels, combobox, text box, and buttons |
| 2 | Custom functions | `make_button()` — button factory; `save_mood()` — validates input and writes to DB; `show_log()` — queries DB and displays results |
| 3 | Does something | `save_mood()` inserts a row into `vibes.db` (SQLite); `show_log()` reads it back |
| 4 | GitHub | You're looking at it! |

## Project Feedback

**Purpose:** A daily mood tracker to practice building a GUI that connects to real persistent storage.

**What I attempted:** A Tkinter app where users pick a mood, add a note, and save it to a SQLite database. Entries are timestamped and retrievable.

**What worked:** The SQLite integration was straightforward using Python's built-in `sqlite3` module. Keeping functions small and focused (`save_mood` only saves, `show_log` only reads) made the code easy to follow. The `make_button()` factory eliminated repeated styling code.

**What didn't work / challenges:** Styling the `ttk.Combobox` to match a dark theme required using `ttk.Style` separately — it doesn't accept the usual `bg`/`fg` options.

**What I'd add in the future:**
- A stats chart showing which moods appear most often
- Date filtering ("show me this week only")
- CSV export so data can be opened in Excel
- A daily reminder using `root.after()`

**What I learned:**
- How to use `sqlite3` to CREATE, INSERT, and SELECT from a local database
- Why a button factory function (`make_button`) saves repetition and makes styling consistent
- How `ttk.Style` works differently from regular `tk` widget options
- How to use `tk.Text` for multi-line input vs `tk.Entry` for single-line
