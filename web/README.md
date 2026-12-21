# Word Hunt

A playable browser version of this assignment. Open `index.html` in any browser, no install.

Guess the five-letter word. Press **Ask the solver** and the page turns your clues into a pattern (for example `-ra-e`) plus floating letters, then runs a JavaScript port of the recursive `wordle()` search from `wordle.cpp` to list every dictionary word that still fits. The browser version adds a prefix check so it does not have to try every letter combination, then drops words that use grey letters.

Word list: the five-letter words from `dict-eng.txt`.

Part of CS Arcade (with Line Boggle in the Hashing repo). Assignment written in 2024, web version built in 2026.
