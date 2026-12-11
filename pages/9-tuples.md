---
layout: quote
---

# Tuples

You've been using lists to group related items together. Python has another sequence type that looks almost identical but with one key difference: **tuples are immutable** — once created, they can't be changed.


**Lists**
```python
# List — mutable (can be changed)
coords_list = [10, 20]
coords_list[0] = 99  # Works fine
```

**Tuples**
```python
# Tuple — immutable (cannot be changed)
coords_tuple = (10, 20)
coords_tuple[0] = 99  # TypeError!
```


---
layout: quote
---

# Working with tuples


Tuples use **parentheses** instead of square brackets:

```python
point = (10, 20)
colors = ("red", "green", "blue")
person = ("Alice", 30, "London")
```

<v-click>

You can access items by index, just like a list:

```python
print(point[0])   # 10
print(person[1])  # 30
print(colors[-1]) # "blue"
```

</v-click>


<v-click>

And iterate through them the same way:

```python
for color in colors:
    print(color)
```

</v-click>

---
layout: quote
---

# Why use a tuple?

[QUESTION] If tuples work like lists for reading, what's the point of using one?

<v-click>

**Answer:** Use a tuple when the data **shouldn't change**. The immutability is a signal and a safeguard — if you accidentally try to modify a tuple, Python raises an error immediately rather than silently corrupting data. Common use cases: coordinates `(x, y)`, RGB colours `(255, 0, 0)`, and fixed config values that should never be overwritten.

</v-click>

<v-click>

And even if you never dicide to use tuples, it's still important to  familiarize ourselves about them because python uses tuples as a foundation of intermediate topics (like `*args`, `unpacking`, `returning multiple values`) functions and methods like `zip()`, `enumerate()`, `dict.items()` also use tuples extensively.


</v-click>

---
layout: quote
---

# When to use a tuple

Use a tuple when the data is **fixed and shouldn't change**:

<v-click>

A coordinate on a map — you wouldn't want this to accidentally change
```python
location = (51.5074, -0.1278)  # London
```

</v-click>


<v-click>

RGB colour values — fixed components
```python
red = (255, 0, 0)
green = (0, 255, 0)
```
</v-click>


<v-click>

Days of the week — always the same, always in order
```python
days = ("Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun")
```

</v-click>

<v-click>

[QUESTION] Look back at the Emoji replace example. Word, Emoji pairs were stored as `['fire', '🔥']`. Would a tuple have been more appropriate there? Why?

</v-click>


---
layout: quote
---

# Tuple unpacking

Python lets you assign each item in a sequence to its own variable in one line — this is called **unpacking**, and it works with any sequence: tuples, lists, or strings.

```python
point = (10, 20)
x, y = point
print(x)  # 10
print(y)  # 20
```

<v-click>

**same as**

```python
point = (10, 20)
x = point[0]
y = point[1]

print(x)  # 10
print(y)  # 20
```
</v-click>


---
layout: quote
---

# Unpacking a list

works with a list too

```python
person = ["Alice", 30, "London"]
name, age, city = person
print(f"{name} is {age} years old and lives in {city}.")
```

<v-click>

You just need the number of variables on the left to match the number of items in the sequence.

</v-click>


---
layout: quote
---

# Mismatched unpacking

[QUESTION] What do you think happens if you try to unpack a tuple of 3 items into 2 variables?

<v-click>

**Answer:** It will produce a syntax error.

Another good opportunity to use an `_` to ignore a variable creation:

```python
nums = [10, 20, 30]

x, y, _ = nums

# even better but now we are entering
# slightly into the intermediate territory
x, y, *_ = nums
```

</v-click>


---
layout: quote
---

# Exercises: tuples

**1. City coordinates**

```python
cities = [
    ("London", 51.5074, -0.1278),
    ("New York", 40.7128, -74.0060),
    ("Tokyo", 35.6895, 139.6917),
]

# Loop through cities
# Unpack each tuple into name, lat, lon
# Print: "London is at 51.5074, -0.1278"
```

<v-click>

**Solution**

```python
for city in cities:
    name, lat, lon = city
    print(f"{name} is at {lat}, {lon}")
```

</v-click>


---
layout: quote
---

# Exercises: tuples

**2. Spot the difference**

```python
my_list = [1, 2, 3]
my_tuple = (1, 2, 3)

# Try these on both and note what works and what doesn't:
# 1. Print the first item
# 2. Change the first item to 99
# 3. Append 4 to it
# 4. Loop through it and print each item
```


---
layout: quote
---

# Spot the difference: solution

```python {*|1-3|5-7|9-11|13-17}
# 1. Works on both
print(my_list[0])   # 1
print(my_tuple[0])  # 1

# 2. Works on list, TypeError on tuple
my_list[0] = 99     # Works
my_tuple[0] = 99    # TypeError!

# 3. Works on list, AttributeError on tuple
my_list.append(4)   # Works
my_tuple.append(4)  # AttributeError!

# 4. Works on both
for item in my_list:
    print(item)
for item in my_tuple:
    print(item)
```



