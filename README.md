# 🎮 Character Creator - Python

A small Python project that creates a game character with full input validation.

Instead of just accepting any input, this program checks everything first — so you can't create a broken character.

## ✨ Features

- Validates character name:
    - Must be a string
    - Cannot be empty
    - Max 10 characters
    - No spaces allowed
- Validates stats (Strength, Intelligence, Charisma):
    - Must be integers
    - Must be between 1 and 4
    - Total must equal 7 points
- Displays stats visually with dots

## 📸 Example Output

ren
STR ●●●●○○○○○○
INT ●●○○○○○○○○
CHA ●○○○○○○○○○

## 🛠️ How to Run

1. Clone the repo
2. Run the file
3. Call the function:

python
create_character('ren', 4, 2, 1)

## 💡 What I Learned

- Input validation with isinstance()
- String manipulation and f-strings
- Returning error messages vs returning data
- Attention to detail — even a full stop can break a test# character-creator