---
layout: quote
---

# Nested loops

You already know that a loop repeats code. A **nested loop** is simply a loop inside another loop.

<v-click>

Each time the outer loop runs once, the inner loop runs **completely from start to finish** before the outer loop moves on to its next step.

</v-click>


---
layout: quote
---

# range inside range

The clearest way to see this is with two `range()` loops. Watch how `j` resets and completes all its values for every single step of `i`:

```python
for i in range(3):
    for j in range(3):
        print(f"outer={i}, inner={j}")
```

<v-click>

```text
outer=0, inner=0
outer=0, inner=1
outer=0, inner=2
outer=1, inner=0
outer=1, inner=1
outer=1, inner=2
outer=2, inner=0
outer=2, inner=1
outer=2, inner=2
```

</v-click>

<v-click>

**Counting iterations:** Total iterations = 3 × 3 = **9**. In general: outer count × inner count.

</v-click>


<v-click>

[QUESTION] How many total iterations would you get with `range(4)` outside and `range(5)` inside?

</v-click>


---
layout: quote
zoom: 1.3
---

# How the inner loop restarts

Trace with `range(2)` for both loops:

````md magic-move {lines:true}
```python {*|1}
for i in range(2):
    for j in range(2):
        print(f"outer={i}, inner={j}")
```

```python {1|2}
for i in range(2):   # i = 0
    for j in range(2):
        print(f"outer={i}, inner={j}")
```

```python {2|3}
for i in range(2):   # i = 0
    for j in range(2):   # j = 0
        print(f"outer={i}, inner={j}")
```

```python {3}
for i in range(2):   # i = 0
    for j in range(2):   # j = 0
        print(f"outer=0, inner=0")
```

```python {3|2}
for i in range(2):   # i = 0
    for j in range(2):   # j = 0
        print(f"outer=0, inner=0")   # outer=0, inner=0
```

```python {2|3}
for i in range(2):   # i = 0
    for j in range(2):   # j = 1
        print(f"outer=0, inner=0")   # outer=0, inner=0
```

```python {3|1}
for i in range(2):   # i = 0
    for j in range(2):   # j = 1
        print(f"outer=0, inner=1")   # outer=0, inner=1
```

```python {1|2}
for i in range(2):   # i = 1
    for j in range(2):   # j = 1
        print(f"outer=0, inner=1")   # outer=0, inner=1
```

```python {2|3}
for i in range(2):   # i = 1
    for j in range(2):   # j = 0
        print(f"outer=0, inner=1")   # outer=0, inner=1
```

```python {3|2}
for i in range(2):   # i = 1
    for j in range(2):   # j = 0
        print(f"outer=1, inner=0")   # outer=1, inner=0
```

```python {2|3}
for i in range(2):   # i = 1
    for j in range(2):   # j = 1
        print(f"outer=1, inner=0")   # outer=1, inner=0
```

```python {3}
for i in range(2):   # i = 1
    for j in range(2):   # j = 1
        print(f"outer=1, inner=1")   # outer=1, inner=1
```

```python {*}
for i in range(2):
    for j in range(2):
        print(f"outer={i}, inner={j}")
```

````


---
layout: quote
---

# A practical example: multiplication table

The outer loop controls the row, the inner loop runs through each multiplier:

```python
for row in range(1, 4):
    for col in range(1, 4):
        print(f"{row} x {col} = {row * col}")
    print()
```

<v-click>

```text
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3

2 x 1 = 2
2 x 2 = 4
2 x 3 = 6

3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
```

</v-click>

<v-click>

[TRY IT] Extend it to a 5×5 table.

</v-click>


---
layout: quote
---

# Nested lists

When you have a list of lists, a nested loop is the natural way to reach every item inside every inner list. The outer loop gives you each inner list, the inner loop gives you each item within it:

````md magic-move {lines:true}
```python
classroom = [
    ["Alice", "Bob", "Charlie"],
    ["Diana", "Eric", "Frank"],
    ["Grace", "Henry", "Iris"]
]

```

```python
classroom = [
    ["Alice", "Bob", "Charlie"],
    ["Diana", "Eric", "Frank"],
    ["Grace", "Henry", "Iris"]
]

for row in classroom:

```

```python
classroom = [
    ["Alice", "Bob", "Charlie"],
    ["Diana", "Eric", "Frank"],
    ["Grace", "Henry", "Iris"]
]

for row in classroom:
    for student in row:
        print(student)
```
````

<v-click>

[QUESTION] How many names get printed in total?

</v-click>

<v-click>

[TRY IT] Add a `print()` after the inner loop to print a blank line between each row.

</v-click>


---
layout: quote
---

# List of strings

Strings are sequences too, so you can loop through a list of words and then through each word's characters:

````md magic-move {lines:true}
```python
words = ["Python", "is", "fun"]

for word in words:
    print(f"Word: {word}")
```


```python
words = ["Python", "is", "fun"]

for word in words:
    print(f"Word: {word}")
    for char in word:
        print(f"  {char}")
```

```python
words = ["Python", "is", "fun"]

for word in words:
    print(f"Word: {word}")
    for char in word:
        print(f"  {char}")
    print()
```


````