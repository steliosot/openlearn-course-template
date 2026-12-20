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

What would change if you put quotation marks around `title` as well? Make a prediction before running **Materials/Example.py**.

## Add two numbers

Suppose you read for five minutes on the bus and two minutes at home. Python can add numbers stored under different names.

```python
on_bus = 5
at_home = 2
minutes = on_bus + at_home
print("Minutes:", minutes)
```

This prints `Minutes: 7`. When you change a number and run the program again, Python calculates the result again.
