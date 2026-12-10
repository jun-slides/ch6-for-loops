---
layout: quote
---

# Exercise: Classify Every Character

Loops through a string and counts how many characters are letters, digits, spaces, and other symbols.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/6c0617b1a321?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.2
---

# Instructions

Given a string, loop through each character and classify it as a letter, digit, space or other.

<v-click>

**Example input:** "Hello, World! 123"


**Expected output**

```text
Letters: 10
Digits: 3
Spaces: 2
Other: 2
```

</v-click>


---
layout: quote
zoom: 1.2
---

# Starting code

```python
text = "Hello, World! 123"

letters = 0
digits = 0
spaces = 0
other = 0

# Loop through each character in text
# Increment the right counter

# Print all four counts
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
text = input("Please type something: ")
print()
```

```python {4-7}
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0
```

```python {9-17}
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0

for char in text:
    if char.lower() in 'abcdefghijklmnopqrstuvwxyz':
        letters += 1
    elif char in '0123456789':
        digits += 1
    elif char == ' ':
        spaces += 1
    else:
        other += 1
```

```python {19-22}
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0

for char in text:
    if char.lower() in 'abcdefghijklmnopqrstuvwxyz':
        letters += 1
    elif char in '0123456789':
        digits += 1
    elif char == ' ':
        spaces += 1
    else:
        other += 1

print(f"Letters: {letters}")
print(f"Digits: {digits}")
print(f"Spaces: {spaces}")
print(f"Other: {other}")
```

```python {*}
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0

for char in text:
    if char.lower() in 'abcdefghijklmnopqrstuvwxyz':
        letters += 1
    elif char in '0123456789':
        digits += 1
    elif char == ' ':
        spaces += 1
    else:
        other += 1

print(f"Letters: {letters}")
print(f"Digits: {digits}")
print(f"Spaces: {spaces}")
print(f"Other: {other}")
```
````




---
layout: quote
zoom: 0.95
---

# Solution 2
you can use `.isalpha()`, `.isdigit()`, `.isspace()` methods to simplify the code


````md magic-move
```python {*}
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0

for char in text:
    if char.lower() in 'abcdefghijklmnopqrstuvwxyz':
        letters += 1
    elif char in '0123456789':
        digits += 1
    elif char == ' ':
        spaces += 1
    else:
        other += 1

print(f"Letters: {letters}")
print(f"Digits: {digits}")
print(f"Spaces: {spaces}")
print(f"Other: {other}")
```

```python
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0

for char in text:
    if char.isalpha():
        letters += 1
    elif char.isdigit():
        digits += 1
    elif char.isspace():
        spaces += 1
    else:
        other += 1

print(f"Letters: {letters}")
print(f"Digits: {digits}")
print(f"Spaces: {spaces}")
print(f"Other: {other}")
```
````