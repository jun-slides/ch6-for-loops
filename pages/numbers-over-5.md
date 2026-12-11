---
layout: quote
---

# Exercise: Numbers over 5

Practises using an `if` filter in a comprehension to keep only certain items.

<v-click>


You have this list:

```python
numbers = [1, 3, 5, 7, 9, 2, 4, 6, 8, 10]
```


Using a list comprehension, create a new list containing only the numbers greater than 5.


**Expected output:** `[7, 9, 6, 8, 10]`

</v-click>


<v-click>

**Solution**

```python
numbers = [1, 3, 5, 7, 9, 2, 4, 6, 8, 10]
big_numbers = [n for n in numbers if n > 5]
print(big_numbers)
```

</v-click>