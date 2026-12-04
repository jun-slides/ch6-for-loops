---
layout: quote
---

# Exercise: Username Generator

Turns a list of full names into lowercase usernames by combining the first initial with the last name.


---
layout: quote
---

# Instructions

You have a list of employee names. Your task is to generate a username for each person by:

<v-clicks>

1. Splitting the name into first and last
2. Taking just the first letter of the first name
3. Combining it with the full last name
4. Converting everything to lowercase
5. Appending the result to a `usernames` list

</v-clicks>

<v-click>

For example, `"Alice Smith"` should produce `"asmith"`.

</v-click>


---
layout: quote
---

# Starting code

```python
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown",
              "Diana Prince"]

usernames = []

for name in full_names:
    # Step 1: Split name into parts
    # Step 2: Get first letter of first name
    # Step 3: Get the last name
    # Step 4: Combine and lowercase
    # Step 5: Append to usernames
    pass

print(usernames)
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown", "Diana Prince"]
usernames = []
```

```python {4-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown", "Diana Prince"]
usernames = []

for name in full_names:
    parts = name.split()
    first_initial = parts[0][0]
    last_name = parts[1]
    username = (first_initial + last_name).lower()
    usernames.append(username)
```

```python {11}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown", "Diana Prince"]
usernames = []

for name in full_names:
    parts = name.split()
    first_initial = parts[0][0]
    last_name = parts[1]
    username = (first_initial + last_name).lower()
    usernames.append(username)

print(usernames)  # ['asmith', 'bjones', 'cbrown', 'dprince']
```

```python {*}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown", "Diana Prince"]
usernames = []

for name in full_names:
    parts = name.split()
    first_initial = parts[0][0]
    last_name = parts[1]
    username = (first_initial + last_name).lower()
    usernames.append(username)

print(usernames)  # ['asmith', 'bjones', 'cbrown', 'dprince']
```
````


---
layout: quote
---

# How one username is built

Trace for the first name:

````md magic-move {lines:true}
```python {*|2}
name = "Alice Smith"
parts = name.split()
first_initial = parts[0][0]
last_name = parts[1]
username = (first_initial + last_name).lower()
```

```python {2}
name = "Alice Smith"
parts = "Alice Smith".split()
first_initial = parts[0][0]
last_name = parts[1]
username = (first_initial + last_name).lower()
```

```python {2|3}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = parts[0][0]
last_name = parts[1]
username = (first_initial + last_name).lower()
```

```python {3}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = ["Alice", "Smith"][0][0]
last_name = parts[1]
username = (first_initial + last_name).lower()
```

```python {3}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "Alice"[0]
last_name = parts[1]
username = (first_initial + last_name).lower()
```

```python {3|4}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "A"
last_name = parts[1]
username = (first_initial + last_name).lower()
```

```python {4}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "A"
last_name = ["Alice", "Smith"][1]
username = (first_initial + last_name).lower()
```

```python {4|5}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "A"
last_name = "Smith"
username = (first_initial + last_name).lower()
```

```python {5}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "A"
last_name = "Smith"
username = ("A" + "Smith").lower()
```

```python {5}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "A"
last_name = "Smith"
username = "ASmith".lower()
```

```python {5}
name = "Alice Smith"
parts = ["Alice", "Smith"]
first_initial = "A"
last_name = "Smith"
username = "asmith"
```

```python {*}
name = "Alice Smith"
parts = name.split()
first_initial = parts[0][0]
last_name = parts[1]
username = (first_initial + last_name).lower()
```

````
