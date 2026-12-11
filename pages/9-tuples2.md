---
layout: quote
---

# Unpacking in the loop header

Look back at the City coordinates solution. We grabbed each tuple, then unpacked it on the next line:

````md magic-move {lines:true}
```python {*|1-2}
for city in cities:
    name, lat, lon = city
    print(f"{name} is at {lat}, {lon}")
```

```python {1|*}
for name, lat, lon in cities:
    print(f"{name} is at {lat}, {lon}")
```
````

<v-click>

Python lets you unpack **directly in the for loop header**. Each item is unpacked into the variables as the loop reaches it. Same rule as before: the number of variables has to match the number of items in each tuple.

</v-click>


---
layout: quote
---

# Tracing the loop

````md magic-move {lines:true}
```python {*|3}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:
    print(word, emoji)
```

```python {3}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # ("fire", "🔥")
    print(word, emoji)
```

```python {3|4}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "fire", emoji = "🔥"
    print(word, emoji)
```

```python {4}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "fire", emoji = "🔥"
    print("fire", "🔥")
```

```python {4}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "fire", emoji = "🔥"
    print("fire", "🔥")  # fire 🔥
```

```python {4|3}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "fire", emoji = "🔥"
    print(word, emoji)
```

```python {3}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # ("water", "💧")
    print(word, emoji)
```

```python {3|4}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "water", emoji = "💧"
    print(word, emoji)
```

```python {4}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "water", emoji = "💧"
    print("water", "💧")
```

```python {4}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "water", emoji = "💧"
    print("water", "💧")  # water 💧
```

```python {4|3}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:  # word = "water", emoji = "💧"
    print(word, emoji)
```

```python {*}
pairs = [("fire", "🔥"), ("water", "💧")]

for word, emoji in pairs:
    print(word, emoji)
```
````


---
layout: quote
---

# Looping over two lists

Say you have two lists that line up: the first name goes with the first score, and so on.

```python
names = ["Alice", "Bob", "Cara"]
scores = [85, 92, 78]

for i in range(len(names)):
    print(names[i], scores[i])
```

<v-click>

[QUESTION] This works. What makes it a bit awkward to read?

</v-click>

<v-click>

**Answer:** The loop is about names and scores, but we're juggling an index `i` and writing `names[i]` and `scores[i]` just to get at them. It would be nicer if Python handed us each name and its score together.

</v-click>


---
layout: quote
---

# The zip function

`zip()` takes two (or more) sequences and pairs up their items, position by position, **into tuples**:

```python
names = ["Alice", "Bob", "Cara"]
scores = [85, 92, 78]

pairs = list(zip(names, scores))
print(pairs)
# [('Alice', 85), ('Bob', 92), ('Cara', 78)]
```

<v-click>

We wrap it in `list()` only to see what's inside. On its own, `print(zip(names, scores))` just shows something like `<zip object at 0x...>`, because zip hands out the pairs one at a time as you loop.

</v-click>


---
layout: quote
---

# Looping with zip

Since zip gives us tuples, we can unpack them right in the loop header:

````md magic-move {lines:true}
```python {*|4}
names = ["Alice", "Bob", "Cara"]
scores = [85, 92, 78]

for i in range(len(names)):
    print(names[i], scores[i])
```

```python {4|5}
names = ["Alice", "Bob", "Cara"]
scores = [85, 92, 78]

for name, score in zip(names, scores):
    print(names[i], scores[i])
```

```python {5|*}
names = ["Alice", "Bob", "Cara"]
scores = [85, 92, 78]

for name, score in zip(names, scores):
    print(name, score)
```
````


---
layout: quote
---

# Uneven lists

[QUESTION] What do you think happens if the lists are different lengths?

```python
names = ["Alice", "Bob", "Cara"]
scores = [85, 92]

for name, score in zip(names, scores):
    print(name, score)
```

<v-click>

**Answer:** zip stops as soon as the **shortest** list runs out, so Cara is silently skipped:

```python
# Alice 85
# Bob 92
```

No error, so it's worth double-checking your lists line up.

</v-click>


---
layout: quote
---

# Counting as you loop

Sometimes you need each item **and** its position:

```python
shopping = ["eggs", "milk", "bread"]

i = 0
for item in shopping:
    print(i, item)
    i += 1
```

<v-click>

[QUESTION] What could go wrong with keeping a counter by hand like this?

</v-click>

<v-click>

**Answer:** It's easy to forget the `i += 1` (every item gets 0), or to put it in the wrong place. It's also three extra lines just to count.

</v-click>


---
layout: quote
---

# The enumerate function

`enumerate()` pairs each item with its index, **again as tuples**:

```python
shopping = ["eggs", "milk", "bread"]

print(list(enumerate(shopping)))
# [(0, 'eggs'), (1, 'milk'), (2, 'bread')]
```

<v-click>

Counting starts at 0, just like indexes. For a human-friendly list, pass `start`:

```python
print(list(enumerate(shopping, start=1)))
# [(1, 'eggs'), (2, 'milk'), (3, 'bread')]
```

</v-click>


---
layout: quote
---

# Looping with enumerate

````md magic-move {lines:true}
```python {*|4}
shopping = ["eggs", "milk", "bread"]

i = 0
for item in shopping:
    print(i, item)
    i += 1
```

```python {4|3,6}
shopping = ["eggs", "milk", "bread"]

i = 0
for i, item in enumerate(shopping):
    print(i, item)
    i += 1
```

```python {*}
shopping = ["eggs", "milk", "bread"]

for i, item in enumerate(shopping):
    print(i, item)
```
````

<v-click>

[QUESTION] Why does `for i, item in ...` work here?

</v-click>

<v-click>

**Answer:** enumerate hands out tuples like `(0, "eggs")`, and we unpack each one in the loop header, exactly like the city tuples.

</v-click>


---
layout: quote
---

# Exercises: zip and enumerate

**1. Report card**

```python
students = ["Alice", "Bob", "Cara"]
grades = [85, 92, 78]

# Loop through both lists together
# Print: "Alice scored 85"
```

<v-click>

**Solution**

```python
for student, grade in zip(students, grades):
    print(f"{student} scored {grade}")
```

</v-click>


---
layout: quote
---

# Exercises: zip and enumerate

**2. Numbered to-do list**

```python
todos = ["Water plants", "Reply to emails", "Go for a run"]

# Print each task with a number, starting from 1:
# 1. Water plants
# 2. Reply to emails
# 3. Go for a run
```

<v-click>

**Solution**

```python
for number, task in enumerate(todos, start=1):
    print(f"{number}. {task}")
```

</v-click>


---
layout: quote
---

# Challenge: zip and enumerate together

**3. Race results**

```python
runners = ["Maya", "Leo", "Sam"]   # already in finishing order
times = [12.4, 12.9, 13.1]

# Print:
# 1. Maya - 12.4s
# 2. Leo - 12.9s
# 3. Sam - 13.1s
```

<v-click>

[HINT] zip gives you `("Maya", 12.4)`. What happens if you enumerate that?

</v-click>

<v-click>

**Solution**

```python
for place, (runner, time) in enumerate(zip(runners, times), start=1):
    print(f"{place}. {runner} - {time}s")
```

Each item enumerate hands out looks like `(1, ("Maya", 12.4))`, so the brackets in the header match that shape.

</v-click>