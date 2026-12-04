---
layout: quote
---

# Pattern Exercises

For each pattern below, study the target output first, then write the code to reproduce it.

<v-click>

Use `"*" * n` to print `n` stars on one line.

</v-click>


---
layout: quote
---

# Pattern 1: Growing Triangle

```text
* 
* * 
* * * 
* * * * 
* * * * * 
```

```python
rows = 5

# Loop from 1 to rows
# Print "*" repeated i times
```

<v-click>

**Solution**

```python
rows = 5

for i in range(1, rows + 1):
    print("*" * i)
```

</v-click>


---
layout: quote
---

# Pattern 2: Shrinking Triangle

```text
* * * * * 
* * * * 
* * * 
* * 
* 
```

```python
rows = 5

# Loop from rows down to 1
# Hint: range(rows, 0, -1)
```

<v-click>

**Solution**

```python
rows = 5

for i in range(rows, 0, -1):
    print("*" * i)
```

</v-click>


---
layout: quote
---

# Pattern 3: Square of Stars

```text
* * * * * 
* * * * * 
* * * * * 
* * * * * 
* * * * * 
```

```python
size = 5

# Loop `size` times
# Each row prints `size` stars
```

<v-click>

**Solution**

```python
size = 5

for i in range(size):
    print("* " * size)
```

</v-click>

<v-click>

[MODIFY] Try making a hollow square — stars only on the border, spaces inside.

</v-click>


---
layout: quote
zoom: 0.8
---

# Pattern 4: Number Staircase

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

```python
rows = 5

# Loop from 1 to rows
# Build a string of numbers from 1 to i, separated by spaces
# Hint: " ".join([str(n) for n in range(1, i + 1)])
```

<v-click>

**Solution**

```python
rows = 5

for i in range(1, rows + 1):
    for j in range(1, i + 1):
        print(j, end=' ')

    print()

# Or a bit advanced, uses something called ' list comprehension'
for i in range(1, rows + 1):
    print(" ".join([str(n) for n in range(1, i + 1)]))
```

</v-click>
