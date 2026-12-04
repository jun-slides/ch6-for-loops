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
---

# Instructions

Given a string, loop through each character and classify it as a letter, digit, space or other. Count each category and print the totals.

<v-click>

**Example input:** "Hello, World! 123"

</v-click>


---
layout: quote
---

# Expected output

```text
Letters: 10
Digits: 3
Spaces: 2
Other: 2
```


---
layout: quote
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
zoom: 0.8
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
---

# How one character is classified

Say the current character is "7":

````md magic-move {lines:true}
```python {*|3}
char = "7"

if char.lower() in 'abcdefghijklmnopqrstuvwxyz':
    letters += 1
elif char in '0123456789':
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

```python {3}
char = "7"

if "7".lower() in 'abcdefghijklmnopqrstuvwxyz':
    letters += 1
elif char in '0123456789':
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

```python {3}
char = "7"

if "7" in 'abcdefghijklmnopqrstuvwxyz':
    letters += 1
elif char in '0123456789':
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

```python {3|5}
char = "7"

if False:
    letters += 1
elif char in '0123456789':
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

```python {5}
char = "7"

if False:
    letters += 1
elif "7" in '0123456789':
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

```python {5|6}
char = "7"

if False:
    letters += 1
elif True:
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

```python {*}
char = "7"

if char.lower() in 'abcdefghijklmnopqrstuvwxyz':
    letters += 1
elif char in '0123456789':
    digits += 1
elif char == ' ':
    spaces += 1
else:
    other += 1
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Try it with "Python 3.11 is awesome!" and verify the counts.

</v-click>

<v-click>

[MODIFY] Change `text` to use `input()` so the user can enter any string.

</v-click>
