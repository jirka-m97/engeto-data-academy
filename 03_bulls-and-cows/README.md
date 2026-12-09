# Bulls and Cows

The second project of the ENGETO Online Python Academy, a console version of the classic
Bulls and Cows guessing game.

## Rules

The program generates a secret 4-digit number. All digits are different and the number
never starts with 0. The player tries to guess it. After each guess the program tells
you:

- **bulls**: how many digits are correct and in the right place
- **cows**: how many digits are in the number but in a different place

The game goes on until you have 4 bulls. It then tells you how many guesses you needed
and how long the game took in seconds.

## Input check

Every guess is checked before it is scored. It must be exactly 4 characters long, contain
only digits, have no repeated digits and not start with 0. If a guess breaks one of these
rules, the program says what was wrong and the game ends.

## Code

The script is split into small functions: one draws the separator lines, one validates
the guess, one generates the secret number, and `main()` runs the game itself. Only the
standard library (`random` and `time`) is used.

```
python Mach_projekt_2_BullsCows_final.py
```
