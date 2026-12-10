---
layout: quote
zoom: 1.1
---

# Building lists with loops

You can create new lists by processing existing ones. Start with an empty list and `.append()` to it inside a loop:

````md magic-move {lines:true}
```python {*|1-2|4-6|8} 
names = ["alice", "bob", "charlie", "diana"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(f"Original:  {names}")
print(f"Uppercase: {uppercase_names}")
```


```python {8|9} 
names = ["alice", "bob", "charlie", "diana"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(f"Original:  {names}")           # Original:  ['alice', 'bob', 'charlie', 'diana']
print(f"Uppercase: {uppercase_names}") 
```

```python {9|*} 
names = ["alice", "bob", "charlie", "diana"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(f"Original:  {names}")           # Original:  ['alice', 'bob', 'charlie', 'diana']
print(f"Uppercase: {uppercase_names}") # Uppercase: ['ALICE', 'BOB', 'CHARLIE', 'DIANA']
```
````


<v-click>

[TRY IT] Change the loop so it builds a list of lowercase names instead of uppercase ones. What one-word change do you need?

</v-click>


---
layout: quote
zoom: 1.2
---

# How the list gets built

Same loop with three names:

````md magic-move {lines:true}
```python {*|2}
names = ["alice", "bob", "charlie"]
uppercase_names = []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {2|3-4}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: []

for name in names:
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {3-4|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: []
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: []
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = "alice".upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|5-6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: []
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = "ALICE"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {6|2,6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: []
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = "ALICE"
    uppercase_names.append("ALICE")

print(uppercase_names)
```

```python {2,6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = "ALICE"
    uppercase_names.append("ALICE")

print(uppercase_names)
```

```python {6|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = "ALICE"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|3-4}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#               ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'alice')
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {3-4|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = "bob".upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|5-6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = "BOB"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {6|2,6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = "BOB"
    uppercase_names.append("BOB")

print(uppercase_names)
```

```python {2,6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = "BOB"
    uppercase_names.append("BOB")

print(uppercase_names)
```

```python {6|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = "BOB"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|3-4}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                       ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'bob')
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {3-4|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = "charlie".upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|5-6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = "CHARLIE"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {6|2,6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = "CHARLIE"
    uppercase_names.append("CHARLIE")

print(uppercase_names)
```

```python {2,6}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB', 'CHARLIE']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = "CHARLIE"
    uppercase_names.append("CHARLIE")

print(uppercase_names)
```

```python {6|5}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB', 'CHARLIE']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = "CHARLIE"
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {5|3-4}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB', 'CHARLIE']
#                                ⬇️
for name in ["alice", "bob", "charlie"]:     # (name = 'charlie')
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {3-4|8|2,8}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB', 'CHARLIE']

for name in ["alice", "bob", "charlie"]:     # no names left, loop ends
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(uppercase_names)
```

```python {8}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB', 'CHARLIE']

for name in ["alice", "bob", "charlie"]:     # no names left, loop ends
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(["ALICE", "BOB", "CHARLIE"])
```

```python {8}
names = ["alice", "bob", "charlie"]
uppercase_names = []     # uppercase_names: ['ALICE', 'BOB', 'CHARLIE']

for name in ["alice", "bob", "charlie"]:     # no names left, loop ends
    upper_name = name.upper()
    uppercase_names.append(upper_name)

print(["ALICE", "BOB", "CHARLIE"])   # ['ALICE', 'BOB', 'CHARLIE']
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

Given a list of full names, extract their initials

**full_names list**
```python
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
```

<v-click>

**Output**
```text
['AS', 'BJ', 'CB']
```

</v-click>

---
layout: quote
zoom: 1.3
---

# Extracting initials: solution

```python
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []

for name in full_names:
    parts = name.split()  # splits "Alice Smith" into ["Alice", "Smith"]
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]  # first letter of each
    initials.append(initial)

print(initials)  # ['AS', 'BJ', 'CB']
```


---
layout: quote
zoom: 1.3
---

# How the initials get built

````md magic-move {lines:true, duration:400}
```python {*|2}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []

for name in full_names:
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {2|3-4}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []

for name in full_names:
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {3-4|5}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {5}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = "Alice Smith".split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {5|5-6}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {6|5,7}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {7|6,8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {6,8|7-8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "Alice"[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {7-8|8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "Alice"[0] + "Smith"[0]
    initials.append(initial)

print(initials)
```

```python {8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "A" + "Smith"[0]
    initials.append(initial)

print(initials)
```

```python {8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "A" + "S"
    initials.append(initial)

print(initials)
```

```python {8|8-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "AS"
    initials.append(initial)

print(initials)
```

```python {9|2,9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: []
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "AS"
    initials.append("AS")

print(initials)
```

```python {2,9|5-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = ["Alice", "Smith"]
    fname = "Alice"
    lname = "Smith"
    initial = "AS"
    initials.append("AS")

print(initials)
```

```python {5-9|3-4}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                  ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Alice Smith')
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {3-4|5}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {5}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = "Bob Jones".split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {5|5-6}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {6|5,7}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {7|6,8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {6,8|7-8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "Bob"[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {7-8|8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "Bob"[0] + "Jones"[0]
    initials.append(initial)

print(initials)
```

```python {8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "B" + "Jones"[0]
    initials.append(initial)

print(initials)
```

```python {8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "B" + "J"
    initials.append(initial)

print(initials)
```

```python {8|8-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "BJ"
    initials.append(initial)

print(initials)
```

```python {9|2,9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "BJ"
    initials.append("BJ")

print(initials)
```

```python {2,9|5-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = ["Bob", "Jones"]
    fname = "Bob"
    lname = "Jones"
    initial = "BJ"
    initials.append("BJ")

print(initials)
```

```python {5-9|3-4}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Bob Jones')
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {3-4|5}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {5}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = "Charlie Brown".split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {5|5-6}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {6|5,7}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {7|6,8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {6,8|7-8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "Charlie"[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {7-8|8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "Charlie"[0] + "Brown"[0]
    initials.append(initial)

print(initials)
```

```python {8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "C" + "Brown"[0]
    initials.append(initial)

print(initials)
```

```python {8}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "C" + "B"
    initials.append(initial)

print(initials)
```

```python {8|8-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "CB"
    initials.append(initial)

print(initials)
```

```python {9|2,9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "CB"
    initials.append("CB")

print(initials)
```

```python {2,9|5-9}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ', 'CB']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = ["Charlie", "Brown"]
    fname = "Charlie"
    lname = "Brown"
    initial = "CB"
    initials.append("CB")

print(initials)
```

```python {5-9|3-4}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ', 'CB']
#                                               ⬇️
for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # (name = 'Charlie Brown')
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {3-4|11|2,11}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ', 'CB']

for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # no names left, loop ends
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```

```python {11}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ', 'CB']

for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # no names left, loop ends
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(["AS", "BJ", "CB"])
```

```python {11}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []     # initials: ['AS', 'BJ', 'CB']

for name in ["Alice Smith", "Bob Jones", "Charlie Brown"]:     # no names left, loop ends
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(["AS", "BJ", "CB"])   # ['AS', 'BJ', 'CB']
```

```python {*}
full_names = ["Alice Smith", "Bob Jones", "Charlie Brown"]
initials = []

for name in full_names:
    parts = name.split()
    fname = parts[0]
    lname = parts[1]
    initial = fname[0] + lname[0]
    initials.append(initial)

print(initials)
```
````


---
layout: quote
---

# Combining loops with conditionals

Loops and `if` statements are a powerful combination. You can check each item and filter it:

Given a list of ages, create two lists, one to store all minor ages and another to store all adult ages
```python
ages = [12, 7, 22, 3, 18, 9, 25]
```


<v-click>

**Output**
```text
[7 3, 9]
[12, 22, 18, 25]
```

</v-click>


---
layout: quote
---

# Combining loops with conditionals

Loops and `if` statements are a powerful combination. You can check each item and filter it:


````md magic-move {lines:true}
```python
ages = [12, 7, 22, 3, 18, 9, 25]

adults = []
minors = []
```

```python
ages = [12, 7, 22, 3, 18, 9, 25]

adults = []
minors = []

for age in ages:
```


```python
ages = [12, 7, 22, 3, 18, 9, 25]

adults = []
minors = []

for age in ages:
    if age >= 18:
        adults.append(age)
    else:
        minors.append(age)
```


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
````

<v-click>

[MODIFY] Add more ages and verify the counts are correct.

</v-click>