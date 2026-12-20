# Keep a log for several days

A list stores several values in order. Here, each number is the page count for one day, starting with Monday.

Copy this program into a plain text file called **log.py**. Save it and run it with Python 3. On a Mac, type `python3` and a space in Terminal, drag **log.py** from Finder into Terminal and press Return.

```python
pages = [5, 8, 3]
print("Monday:", pages[0])
print("Pages so far:", sum(pages))
```

Python starts counting positions at zero. The expression `pages[0]` reads the first entry. The function `sum(pages)` adds every number in the list. The example should show 5 pages for Monday and 16 pages in total.

## Try it

1. Change the first output line to show Tuesday's page count. Use the list to look up the value. Run your file and compare the result with the second entry.
2. On Thursday you read 7 pages. Add that day to the end of the list, separating the entries with commas. Predict the new total before you run the program again.

<!-- openlearn:question
prompt: "After you add Thursday at the end of the list, which expression reads Tuesday’s page count?"
choices:
  - "pages[2]"
  - "pages[1]"
  - "pages[3]"
correct: 2
hint: "If Monday is at index zero, which index comes next?"
-->
