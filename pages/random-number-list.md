---
layout: quote
---

# Exercise: Random number list

Uses a list comprehension with `random.randint` to generate a list of random numbers.


---
layout: quote
---

# Instructions

Import `random`, then write a list comprehension that generates 10 random numbers between 1 and 100.

<v-click>

*Hint: use `_` as your loop variable — it's a Python convention meaning "I don't actually need this value".*

</v-click>

<v-click>

**Expected output:** a list of 10 numbers, e.g. `[42, 7, 83, 16, 55, 91, 3, 67, 28, 74]` (yours will be different every run!)

</v-click>


---
layout: quote
---

# Solution

```python
import random
nums = [random.randint(1, 100) for _ in range(10)]
print(nums)
```
