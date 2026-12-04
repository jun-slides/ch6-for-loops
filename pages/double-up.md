---
layout: quote
---

# Exercise: Double up

Practises writing a basic list comprehension that transforms every item — no filter needed.


---
layout: quote
---

# Instructions

Using a list comprehension, create a list where every number from 1 to 5 is doubled.

<v-click>

**Expected output:** `[2, 4, 6, 8, 10]`

</v-click>


---
layout: quote
---

# Solution

```python
doubles = [n * 2 for n in range(1, 6)]
print(doubles)
```
