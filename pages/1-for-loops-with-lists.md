---
layout: quote
---

# Looping through every item in a list

You'll often want to run through all entries in a list, performing the same task with each item.

<v-clicks>

- In a list of numbers, you might want to perform the same statistical operation on every element
- Or perhaps you'll want to display each headline from a list of articles on a website

</v-clicks>

<v-click>

When you want to do the same action with every item in a list, you can use Python's `for` loop.

</v-click>


---
layout: quote
---

# What is a loop?

The purpose of a loop is to simply **repeat the same code multiple times**.

<v-click>

There are two kinds of loops: `for` loop and `while` loop. In this chapter we will look at `for` loops.

</v-click>

<v-click>

A `for` loop lets you **iterate through a list** — that is, run the same code for each item in a list.

</v-click>


---
layout: quote
---

# Your first for loop

```python
students = ["Alice", "Bob", "Charlie", "Diana", "Eric"]

for student in students:
    print(f"Hello {student}!")
```

<v-click>

Output

</v-click>

<v-click>

```text
Hello Alice!
Hello Bob!
Hello Charlie!
Hello Diana!
Hello Eric!
```

</v-click>


---
layout: quote
---

# My for loop animation

````md magic-move {lines:true}
```python {*|1|3-5|4}
students = ["Alice", "Bob", "Charlie"]


for student in students:
    print(f"Hello {student}!")
```


```python {3-4|5}
students = ["Alice", "Bob", "Charlie"]

#                 ⬇️   
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print(f"Hello {student}!")
```

```python {5}
students = ["Alice", "Bob", "Charlie"]

#                 ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print("Hello alice!")
```


```python {3-4|5}
students = ["Alice", "Bob", "Charlie"]

#                         ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Bob')
    print(f"Hello {student}!")
```

```python {5}
students = ["Alice", "Bob", "Charlie"]

#                         ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Bob')
    print("Hello Bob!")
```

```python {3-4|5}
students = ["Alice", "Bob", "Charlie"]

#                                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print(f"Hello {student}!")
```



```python {5}
students = ["Alice", "Bob", "Charlie"]

#                                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print("Hello Charlie!")
```

```python {5|*}
students = ["Alice", "Bob", "Charlie"]

#                                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print(f"Hello {student}!")
```

````


---
layout: quote
---

# How the loop runs

Same loop with three names, step by step:

````md magic-move {lines:true}
```python {*|3}
students = ["Alice", "Bob", "Charlie"]

for student in students:
    print(f"Hello {student}!")
```

```python {3|4}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Alice"
    print(f"Hello {student}!")
```

```python {4}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Alice"
    print(f"Hello Alice!")
```

```python {4|3}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Alice"
    print(f"Hello Alice!")   # Hello Alice!
```

```python {3|4}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Bob"
    print(f"Hello Alice!")   # Hello Alice!
```

```python {4|3}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Bob"
    print(f"Hello Bob!")   # Hello Bob!
```

```python {3|4}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Charlie"
    print(f"Hello Bob!")   # Hello Bob!
```

```python {4}
students = ["Alice", "Bob", "Charlie"]

for student in students:   # student = "Charlie"
    print(f"Hello Charlie!")   # Hello Charlie!
```

```python {*}
students = ["Alice", "Bob", "Charlie"]

for student in students:
    print(f"Hello {student}!")
```

````


---
layout: quote
---

# How it works

<v-clicks>

1. `for student in students:` — go through each item in the list
2. `student` is a variable that holds the current item
3. The indented code runs once for each item

</v-clicks>



---
layout: quote
---

# Another example

```python
fruits = ["apple", "banana", "orange", "grape"]

for fruit in fruits:
    print(f"I like {fruit}!")
```
