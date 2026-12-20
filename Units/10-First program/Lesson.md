# How a reading log works

The example records a single reading session. Its first two lines give names to the values you want to keep.

```python
title = "Treasure Island"
pages = 12
print("Book:", title)
```

In Python, `=` assigns a value to a name. The quotation marks tell Python that `"Treasure Island"` is text. The value `12` is a number.

## Display a value

In the `print` line, `"Book:"` is a label. After the comma, `title` asks Python to look up the value attached to that name.

Open **Example.py** under **Materials**. Predict both lines of output before running a copy with Python 3.

On a Mac, open Terminal and run `python3 --version`. If you don't see a Python 3 version, ask your instructor for help. Type `python3` followed by a space, drag your saved file from Finder into Terminal and press Return.

## Add two numbers

Suppose you read for five minutes on the bus and two minutes at home. Python can add numbers stored under different names.

```python
on_bus = 5
at_home = 2
minutes = on_bus + at_home
print("Minutes:", minutes)
```

This prints `Minutes: 7`. When you change a number and run the program again, Python calculates the result again.

<!-- openlearn:question
prompt: "If you change at_home from 2 to 4 and run the program again, how many minutes will it report?"
choices:
  - "7"
  - "9"
  - "11"
correct: 2
hint: "Which two values does Python add when it runs the minutes calculation again?"
-->

<!-- openlearn:question
for: "Materials/Example.py"
prompt: "What would the first line display if you put quotation marks around title in the print call?"
choices:
  - "Book: title"
  - "Book: Treasure Island"
  - "Book: 12"
correct: 1
hint: "What do the quotation marks around the label tell Python to print?"
-->
