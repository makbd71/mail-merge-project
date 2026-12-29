# Mail Merge Project

This Python program writes a personal letter for each person on a list. One letter goes in, and one named letter per person comes out.

It is based on the mail merge project from the 100 Days of Python course. The sample names and letter come from the course. I solved it two ways: with a class and with a `for` loop.

## Files

| File | What it does |
|---|---|
| `Create letter.py` | Class version. Each `Letter` object writes and saves its own letter. |
| `sing_for_loop.py` | `for` loop version. Uses `replace()` to put each name in the letter. |
| `starting_letter.txt.py` | An early draft. It is not finished and does not run. |
| `main.py` | The task instructions from the course |
| `Input/Letters/starting_letter.txt` | The letter template from the course |
| `Input/Names/invited_names.txt` | The list of names from the course |
| `Output/ReadyToSend/` | The finished letters |

## How to Run

1. Install Python 3.
2. Run one of the two versions:

   ```
   python "Create letter.py"
   ```

   ```
   python sing_for_loop.py
   ```

Each one creates 8 letters, such as `letter_for_Aang.txt`, in the folder you run it from.

## Example

```
Dear Aang,
You are invited to my birthday this Saturday.
Hope you can make it!
Angela
```

## What I Practiced

- Creating a class with `__init__` and methods
- Creating objects in a `for` loop
- Using `replace()` to change text
- Writing files with `with open()`

## Known Limits

- The names and the letter are typed inside the code. The programs do not read the `Input` files yet.
- New letters are not saved in `Output/ReadyToSend`. They have to be moved there.

## Author

Mohammad Anowarul Kabir: [GitHub](https://github.com/makbd71)
