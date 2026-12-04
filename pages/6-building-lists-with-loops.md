---
layout: quote
---

# Building lists with loops

You can create new lists by processing existing ones. Start with an empty list and `.append()` to it inside a loop:

```python
names = ["alice", "bob", "charlie", "diana"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(f"Original:  {names}")
print(f"Uppercase: {uppercase_names}")
```

<v-click>

[TRY IT] Change the loop so it builds a list of lowercase names instead of uppercase ones. What one-word change do you need?

</v-click>


---
layout: quote
---

# How the list gets built

Same loop with three names:

````md magic-move {lines:true}
```python {*|4}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {4|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "alice"
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "alice"
    upper_name = "alice".upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|6}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "alice"
    upper_name = "ALICE"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {6|4}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "alice"
    upper_name = "ALICE"
    uppercase_names.append("ALICE")   # ["ALICE"]

print(uppercase_names)
```

```python {4|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "bob"
    upper_name = "ALICE"
    uppercase_names.append("ALICE")   # ["ALICE"]

print(uppercase_names)
```

```python {5|6}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "bob"
    upper_name = "BOB"
    uppercase_names.append("ALICE")   # ["ALICE"]

print(uppercase_names)
```

```python {6|4}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "bob"
    upper_name = "BOB"
    uppercase_names.append("BOB")   # ["ALICE", "BOB"]

print(uppercase_names)
```

```python {4|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "charlie"
    upper_name = "BOB"
    uppercase_names.append("BOB")   # ["ALICE", "BOB"]

print(uppercase_names)
```

```python {5|6}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "charlie"
    upper_name = "CHARLIE"
    uppercase_names.append("BOB")   # ["ALICE", "BOB"]

print(uppercase_names)
```

```python {6|8}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "charlie"
    upper_name = "CHARLIE"
    uppercase_names.append("CHARLIE")   # ["ALICE", "BOB", "CHARLIE"]

print(uppercase_names)
```

```python {8}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:   # name = "charlie"
    upper_name = "CHARLIE"
    uppercase_names.append("CHARLIE")   # ["ALICE", "BOB", "CHARLIE"]

print(uppercase_names)   # ["ALICE", "BOB", "CHARLIE"]
```

```python {*}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

````


---
layout: quote
---

# Another example: extracting initials

```python
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []

for name in full_names:
    parts = name.split()  # splits "Alice Smith" into ["Alice", "Smith"]
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]  # first letter of each
    initials.append(initial)

print(initials)  # ["AS", "BJ", "CB"]
```


---
layout: quote
---

# Combining loops with conditionals

Loops and `if` statements are a powerful combination. You can check each item and filter it:

```python
ages = [12, 7, 22, 3, 18, 9, 25]

adults = []
minors = []

for age in ages:
    if age >= 18:
        adults.append(age)
    else:
        minors.append(age)

print(f"Total people: {len(ages)}")
print(f"Adults ({len(adults)}): {adults}")
print(f"Minors ({len(minors)}): {minors}")
```

<v-click>

[MODIFY] Add more ages and verify the counts are correct.

</v-click>
