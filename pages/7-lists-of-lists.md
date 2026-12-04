---
layout: quote
---

# Lists of lists

A **list of lists** (also called a nested list) is a list where each item is itself a list. This is useful when you want to keep related data together — like a name and a price, or a row in a table.

```python
# Instead of two separate lists that can get out of sync:
names = ["Alice", "Bob", "Charlie"]
scores = [85, 92, 78]

# Use a list of lists — each person is one item:
students = [
    ["Alice", 85],
    ["Bob", 92],
    ["Charlie", 78]
]
```


---
layout: quote
---

# Accessing items in a nested list

```python
students = [
    ["Alice", 85],
    ["Bob", 92],
    ["Charlie", 78]
]

print(students[0])      # ["Alice", 85]  — the whole first item
print(students[0][0])   # "Alice"        — first element of first item
print(students[0][1])   # 85             — second element of first item
```

<v-click>

[PREDICT] What does `students[2][0]` print? And `students[1][1]`?

</v-click>


---
layout: quote
---

# Looping through a list of lists

When you loop over a nested list, each iteration gives you one inner list:

```python
students = [
    ["Alice", 85],
    ["Bob", 92],
    ["Charlie", 78]
]

for student in students:
    name = student[0]
    score = student[1]
    print(f"{name}: {score}")
```

<v-click>

[MODIFY] Print only students with a score of 80 or above.

</v-click>


---
layout: quote
---

# How the nested loop reads each item

Trace with two students:

````md magic-move {lines:true}
```python {*|3}
students = [["Alice", 85], ["Bob", 92]]

for student in students:
    name = student[0]
    score = student[1]
    print(f"{name}: {score}")
```

```python {3|4}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Alice", 85]
    name = student[0]
    score = student[1]
    print(f"{name}: {score}")
```

```python {4}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Alice", 85]
    name = ["Alice", 85][0]
    score = student[1]
    print(f"{name}: {score}")
```

```python {4|5}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Alice", 85]
    name = "Alice"
    score = student[1]
    print(f"{name}: {score}")
```

```python {5}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Alice", 85]
    name = "Alice"
    score = ["Alice", 85][1]
    print(f"{name}: {score}")
```

```python {5|6}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Alice", 85]
    name = "Alice"
    score = 85
    print(f"{name}: {score}")
```

```python {6|3}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Alice", 85]
    name = "Alice"
    score = 85
    print(f"Alice: 85")
```

```python {3|4}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Bob", 92]
    name = "Alice"
    score = 85
    print(f"Alice: 85")
```

```python {4|5}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Bob", 92]
    name = "Bob"
    score = 85
    print(f"Alice: 85")
```

```python {5|6}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Bob", 92]
    name = "Bob"
    score = 92
    print(f"Alice: 85")
```

```python {6}
students = [["Alice", 85], ["Bob", 92]]

for student in students:   # student = ["Bob", 92]
    name = "Bob"
    score = 92
    print(f"Bob: 92")
```

```python {*}
students = [["Alice", 85], ["Bob", 92]]

for student in students:
    name = student[0]
    score = student[1]
    print(f"{name}: {score}")
```

````
