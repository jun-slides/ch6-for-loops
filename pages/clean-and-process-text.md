---
layout: quote
---

# Exercise: Clean and Process Text

Takes a messy list of strings, strips whitespace, lowercases, and removes empty entries — all in one comprehension.

```python
raw_data = ["  Alice ", "BOB", "", "  ", "Charlie ", "DAVE"]
```

Clean: strip whitespace, lowercase, remove empty entries

Expected: `['alice', 'bob', 'charlie', 'dave']`



---
layout: quote
---

# Exercise: Clean and Process Text


**Starting code**

```python
raw_data = ["  Alice ", "BOB", "", "  ", "Charlie ", "DAVE"]

# Clean: strip whitespace, lowercase, remove empty entries
# Expected: ['alice', 'bob', 'charlie', 'dave']

cleaned = []  # Replace with a comprehension
print(cleaned)
```

<v-click>

**Solution**

```python
raw_data = ["  Alice ", "BOB", "", "  ", "Charlie ", "DAVE"]
cleaned = [name.strip().lower() for name in raw_data if name.strip()]
print(cleaned)  # ['alice', 'bob', 'charlie', 'dave']
```

</v-click>

<v-click>

[QUESTION] What does `if name.strip()` actually check? What happens without it?

</v-click>
