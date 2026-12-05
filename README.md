# Guess & Count

A menu-driven Python command-line program with two tools.
Project 02 – InternCircle Python Programming Internship.

## Features

### 1. Number Guessing Game
- The computer picks a random number from 1 to 100 using the `random` module
- The player gets 10 attempts, with "Too high" / "Too low" hints
- Invalid input (letters, numbers outside 1–100) never crashes the game
- Play again option and best score tracking

**Scoring rule:** the score starts at 100 and drops by 10 for every wrong guess. If all 10 attempts are used, the score is 0.

### 2. Word Counter
- Reads a text file (default: `sample.txt`)
- Ignores case and punctuation
- Counts words with a dictionary and shows the top 10 sorted by frequency
- Shows total words and unique words
- Option to skip common words like "the" and "and", which otherwise dominate the results
- Friendly message for a missing or empty file

## How to run
```
python guess_and_count.py
```
Then choose from the menu: 1 = Game, 2 = Word Counter, 3 = Quit.

## Sample word count (sample.txt, common words skipped)
```
Rank  Word           Count
--------------------------
1     hare               6
2     tortoise           6
3     race               4
```# guess-and-count
Python number guessing game with scoring and a word frequency counter (InternCircle Project 2)
