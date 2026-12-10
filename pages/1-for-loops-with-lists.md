---
layout: quote
zoom: 1.1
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
zoom: 1.2
---

# What is a loop?

The purpose of a loop is to simply **repeat the same code multiple times**.

<v-click>

There are two kinds of loops: `for` loop and `while` loop. 

</v-click>

<v-click>

In this chapter we will look at `for` loops.
</v-click>

<v-click>

A `for` loop lets you **iterate through a list** — that is, run the same code for each item in a list.

</v-click>


---
layout: quote
zoom: 1.2
---

# Your first for loop

````md magic-move {lines:true}
```python
students = ["Alice", "Bob", "Charlie", "Diana", "Eric"]
```

```python
students = ["Alice", "Bob", "Charlie", "Diana", "Eric"]

for student in students:
    print(f"Hello {student}!")
```
````

<v-click>

Output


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
zoom: 1.2
---

# How it works

<v-clicks>

1. `for student in students:` — go through each item in the list
2. `student` is a variable that holds the current item
3. The indented code runs once for each item

</v-clicks>



---
layout: quote
zoom: 1.4
---

# for loop animation

````md magic-move {lines:true}
```python {*|4}
students = ["Alice", "Bob", "Charlie"]


for student in students:
    print(f"Hello {student}!")
```

```python {3-4|5}
students = ["Alice", "Bob", "Charlie"]

#                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print(f"Hello {student}!")
```

```python {3,5}
students = ["Alice", "Bob", "Charlie"]

#                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print("Hello Alice!")
```

```python {3,5}
students = ["Alice", "Bob", "Charlie"]

#                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print("Hello Alice!")   # Hello Alice!
```

```python {3,5|3-4}
students = ["Alice", "Bob", "Charlie"]

#                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print(f"Hello {student}!")
```

```python {3-4|5}
students = ["Alice", "Bob", "Charlie"]

#                          ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Bob')
    print(f"Hello {student}!")
```

```python {3,5}
students = ["Alice", "Bob", "Charlie"]

#                          ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Bob')
    print("Hello Bob!")
```

```python {3,5}
students = ["Alice", "Bob", "Charlie"]

#                          ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Bob')
    print("Hello Bob!")   # Hello Bob!
```

```python {3,5|3-4}
students = ["Alice", "Bob", "Charlie"]

#                          ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Bob')
    print(f"Hello {student}!")
```

```python {3-4|5}
students = ["Alice", "Bob", "Charlie"]

#                                   ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print(f"Hello {student}!")
```

```python {3,5}
students = ["Alice", "Bob", "Charlie"]

#                                   ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print("Hello Charlie!")
```

```python {3,5}
students = ["Alice", "Bob", "Charlie"]

#                                   ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print("Hello Charlie!")   # Hello Charlie!
```

```python {3,5|3-4}
students = ["Alice", "Bob", "Charlie"]

#                                   ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Charlie')
    print(f"Hello {student}!")
```

```python {3-4}
students = ["Alice", "Bob", "Charlie"]


for student in ["Alice", "Bob", "Charlie"]:     # no items left, loop ends
    print(f"Hello {student}!")
```

```python {*}
students = ["Alice", "Bob", "Charlie"]


for student in students:
    print(f"Hello {student}!")
```
````




---
layout: quote
zoom: 1.2
---

# Another example

```python
fruits = ["apple", "banana", "orange", "grape"]

for fruit in fruits:
    print(f"I like {fruit}!")
```

<v-click>

Output


```text
I like apple!
I like banana!
I like orange!
I like grape!
```

</v-click>

---
layout: quote
zoom: 1.2
---

# for loop animation

````md magic-move {lines:true}
```python {*|4}
fruits = ["apple", "banana", "orange", "grape"]


for fruit in fruits:
    print(f"I like {fruit}!")
```

```python {3-4|5}
fruits = ["apple", "banana", "orange", "grape"]

#                ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'apple')
    print(f"I like {fruit}!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'apple')
    print("I like apple!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'apple')
    print("I like apple!")   # I like apple!
```

```python {3,5|3-4}
fruits = ["apple", "banana", "orange", "grape"]

#                ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'apple')
    print(f"I like {fruit}!")
```

```python {3-4|5}
fruits = ["apple", "banana", "orange", "grape"]

#                         ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'banana')
    print(f"I like {fruit}!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                         ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'banana')
    print("I like banana!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                         ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'banana')
    print("I like banana!")   # I like banana!
```

```python {3,5|3-4}
fruits = ["apple", "banana", "orange", "grape"]

#                         ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'banana')
    print(f"I like {fruit}!")
```

```python {3-4|5}
fruits = ["apple", "banana", "orange", "grape"]

#                                   ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'orange')
    print(f"I like {fruit}!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                                   ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'orange')
    print("I like orange!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                                   ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'orange')
    print("I like orange!")   # I like orange!
```

```python {3,5|3-4}
fruits = ["apple", "banana", "orange", "grape"]

#                                   ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'orange')
    print(f"I like {fruit}!")
```

```python {3-4|5}
fruits = ["apple", "banana", "orange", "grape"]

#                                            ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'grape')
    print(f"I like {fruit}!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                                            ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'grape')
    print("I like grape!")
```

```python {3,5}
fruits = ["apple", "banana", "orange", "grape"]

#                                            ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'grape')
    print("I like grape!")   # I like grape!
```

```python {3,5|3-4}
fruits = ["apple", "banana", "orange", "grape"]

#                                            ⬇️
for fruit in ["apple", "banana", "orange", "grape"]:     # (fruit = 'grape')
    print(f"I like {fruit}!")
```

```python {3-4}
fruits = ["apple", "banana", "orange", "grape"]


for fruit in ["apple", "banana", "orange", "grape"]:     # no items left, loop ends
    print(f"I like {fruit}!")
```

```python {*}
fruits = ["apple", "banana", "orange", "grape"]


for fruit in fruits:
    print(f"I like {fruit}!")
```
````