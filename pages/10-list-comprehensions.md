---
layout: quote
---

# List comprehensions

You've been building lists with loops like this:

```python
numbers = [1, 2, 3, 4, 5]
squares = []

for n in numbers:
    squares.append(n ** 2)

print(squares)  # [1, 4, 9, 16, 25]
```


---
layout: quote
---

# The comprehension way

Python has a shorter way to write this — called a **list comprehension**:

```python
numbers = [1, 2, 3, 4, 5]
squares = [n ** 2 for n in numbers]

print(squares)  # [1, 4, 9, 16, 25]
```

<v-click>

The pattern is: `[expression for item in iterable]`

</v-click>

<v-click>

Read it left to right: *"give me n ** 2, for each n in numbers"*.

</v-click>


---
layout: quote
---

# How a comprehension is evaluated

````md magic-move {lines:true}
```python {*|2}
numbers = [1, 2, 3]
squares = [n ** 2 for n in numbers]
```

```python {2}
numbers = [1, 2, 3]
squares = [n ** 2 for n in [1, 2, 3]]
```

```python {2}
numbers = [1, 2, 3]
squares = [1 ** 2, 2 ** 2, 3 ** 2]
```

```python {2}
numbers = [1, 2, 3]
squares = [1, 4, 9]
```

```python {*}
numbers = [1, 2, 3]
squares = [n ** 2 for n in numbers]
```

````


---
layout: quote
---

# More examples

```python {*|4-5|7-8|10-11}
names = ["alice", "bob", "charlie"]

# Uppercase every name
upper = [name.upper() for name in names]
# ["ALICE", "BOB", "CHARLIE"]

# Get the length of each name
lengths = [len(name) for name in names]
# [5, 3, 7]

# Double every number in a range
doubles = [n * 2 for n in range(1, 6)]
# [2, 4, 6, 8, 10]
```


---
layout: quote
---

# Filtering with if

Sometimes you only want to keep certain items from a list. Here's how you'd do that with a regular loop:

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = []
for n in numbers:
    if n % 2 == 0:
        evens.append(n)
print(evens)  # [2, 4, 6, 8, 10]
```


---
layout: quote
---

# Filtering with a comprehension

You can do exactly the same thing with a list comprehension — just add `if` at the end:

```python
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = [n for n in numbers if n % 2 == 0]
print(evens)  # [2, 4, 6, 8, 10]
```

<v-click>

Pattern: `[expression for item in iterable if condition]`

</v-click>

<v-click>

[TRY IT] Modify the evens comprehension to collect only numbers greater than 5 instead.

</v-click>
