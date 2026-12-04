---
layout: quote
---

# Exercise: Clean and Process Text

Takes a messy list of strings, strips whitespace, lowercases, and removes empty entries — all in one comprehension.


---
layout: quote
---

# Instructions

<v-clicks>

1. Start with a list of raw strings — some with extra spaces, some empty or whitespace-only
2. Use `.strip()` to clean each entry and `.lower()` to normalize case
3. Filter out entries that are empty after stripping (empty strings are falsy)
4. Do it all in a single comprehension

</v-clicks>


---
layout: quote
---

# Starting code

```python
raw_data = ["  Alice ", "BOB", "", "  ", "Charlie ", "DAVE"]

# Clean: strip whitespace, lowercase, remove empty entries
# Expected: ['alice', 'bob', 'charlie', 'dave']

cleaned = []  # Replace with a comprehension
print(cleaned)
```


---
layout: quote
---

# Solution

```python
raw_data = ["  Alice ", "BOB", "", "  ", "Charlie ", "DAVE"]
cleaned = [name.strip().lower() for name in raw_data if name.strip()]
print(cleaned)  # ['alice', 'bob', 'charlie', 'dave']
```


---
layout: quote
---

# Your turn

<v-click>

[QUESTION] What does `if name.strip()` actually check? What happens without it?

</v-click>
