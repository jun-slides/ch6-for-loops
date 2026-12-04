---
layout: quote
---

# Built-in math functions: min(), max(), sum()

Once you have a list of numbers, Python gives you three built-in functions that save you from writing a loop manually:

```python {*|3|4|5|*}
scores = [85, 92, 78, 90, 88]

print(min(scores))    # 78
print(max(scores))    # 92
print(sum(scores))    # 433
```

<v-click>

You've already written loops that manually track the lowest, highest, and total — those exercises taught you *how* it works. In real code you'd just use these functions directly.

</v-click>


---
layout: quote
---

# Combining them

You can combine them:

```python
scores = [85, 92, 78, 90, 88]
average = sum(scores) / len(scores)
print(f"Average: {average:.1f}")  # Average: 86.6
```
