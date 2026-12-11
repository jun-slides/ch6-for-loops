---
layout: quote
---

# Exercise: 2. Flatten a nested list

Given a nested list, collect every item into a single flat list using nested loops.



```python
nested = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

Expected: `[1, 2, 3, 4, 5, 6, 7, 8, 9]`

---
layout: quote
---

# Exercise: 2. Flatten a nested list


**Starting code**

```python
nested = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

# Create an empty list called flat
# Use nested loops to append each number to flat
# Print flat
# Expected: [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

<v-click>

**Solution**

```python
flat = []
for inner in nested:
    for item in inner:
        flat.append(item)
print(flat)
```

</v-click>