# Text analyzer

The first project of the ENGETO Online Python Academy. It is a small console app that
analyses a short English text.

## How it works

1. The app asks for a username and a password and checks them against a few demo users
   defined at the top of the script. Unknown users are sent away and the app stops.
2. The user chooses one of three sample texts by typing 1, 2 or 3. Any other input ends
   the program with a message.
3. The text is split into words and punctuation is removed with a regular expression.
4. The app prints:
   - the total number of words
   - how many words start with a capital letter, are all upper case or all lower case
   - how many numbers there are and their sum
   - a histogram showing how many words have each length, drawn with `*` characters

## Files

- `Mach_projekt_1.py`: the app itself.
- `task_template.py`: the three sample texts in the `TEXTS` list. It has to stay in the
  same folder, because the app imports it.

## Running it

Only the Python standard library is needed.

```
python Mach_projekt_1.py
```
