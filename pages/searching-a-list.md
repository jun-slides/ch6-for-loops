---
layout: quote
---

# Exercise: Searching a list

Uses a loop and `range()` to search through a list.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/a97c89e3bf74?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>

---
layout: quote
zoom: 1.1
---

# Exercise 1: Name Finder

Ask the user to type a name and find its index in the list.

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = input("Enter a name: ")

```

<br>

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


<v-click>

[QUESTION] What happens if you search for a name that isn't in the list?

</v-click>


---
layout: quote
---

# Exercise 2: Index Lookup

Ask the user to enter an index and print the name stored at that position.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/a97c89e3bf74?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Exercise 2: Index Lookup

**Starting code**

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))
```

<v-click>

**Solution**

````md magic-move {lines:true}
```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))

for i in range(len(names)):
    if i == search:
        print(f"At index {i}: {names[i]}")
        break  # we will talk about break in a later section
```



```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))

# You don't actually need a for loop to solve this exercise.
name = names[search]
print(f"At index {search}: {name}")
```

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']
search = int(input("Enter an index: "))

# You don't actually need a for loop to solve this exercise.
if search >= 0 and search < len(names):   # avoiding index erra
    name = names[search]
    print(f"At index {search}: {name}")
```
````

</v-click>