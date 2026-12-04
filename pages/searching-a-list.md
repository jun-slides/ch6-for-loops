---
layout: quote
---

# Exercise: Searching a list

Uses a loop and `range()` to search through a list — finding a name's position, or the name at a given position.


---
layout: quote
zoom: 0.9
---

# Exercise 1: Name Finder

Ask the user to type a name and find its index in the list.

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = input("Enter a name: ")

# Loop through using range(len(names))
# If the name at index i matches search, print the index
```

<v-click>

**Solution**

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = input("Enter a name: ")

# this is where loop is kind of mandatory, however.
# you could use lst.index() method that does the same thing.
for i in range(len(names)):
    if names[i] == search:
        print(f"{search} is at index {i}")
```

</v-click>


---
layout: quote
---

# Your turn

<v-click>

[QUESTION] What happens if you search for a name that isn't in the list?

</v-click>


---
layout: quote
---

# Exercise 2: Index Lookup

Ask the user to enter an index and print the name stored at that position.

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))
```


---
layout: quote
---

# Solution

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))

for i in range(len(names)):
    if i == search:
        print(f"At index {i}: {names[i]}")
        break  # we will talk about break in a later section
```


---
layout: quote
---

# Solution 2

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))

# You don't actually need a for loop to solve this exercise.
name = names[search]
print(f"At index {search}: {name}")
```
