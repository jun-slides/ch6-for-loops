---
layout: quote
zoom: 1.2
---

# Iterating over strings

strings and lists are both **sequences**. That means you can loop through a string just like a list, one character at a time.

```python
name = "Python"

for letter in name:
    print(letter)
```


<v-click>

Output:

```text
P
y
t
h
o
n
```

</v-click>


---
layout: quote
zoom: 1.4
---

# How the string loop runs

````md magic-move {lines:true, duration:400}
```python {*|3}
name = "Python"

for letter in name:
    print(letter)
```

```python {3}
name = "Python"

for letter in "Python":
    print(letter)
```

```python {2-3|4}
name = "Python"
#              ↓
for letter in "Python":     # (letter = 'P')
    print(letter)
```

```python {2,4}
name = "Python"
#              ↓
for letter in "Python":     # (letter = 'P')
    print("P")
```

```python {2,4}
name = "Python"
#              ↓
for letter in "Python":     # (letter = 'P')
    print("P")   # P
```

```python {2,4|2-3}
name = "Python"
#              ↓
for letter in "Python":     # (letter = 'P')
    print(letter)
```

```python {2-3|4}
name = "Python"
#               ↓
for letter in "Python":     # (letter = 'y')
    print(letter)
```

```python {2,4}
name = "Python"
#               ↓
for letter in "Python":     # (letter = 'y')
    print("y")
```

```python {2,4}
name = "Python"
#               ↓
for letter in "Python":     # (letter = 'y')
    print("y")   # y
```

```python {2,4|2-3}
name = "Python"
#               ↓
for letter in "Python":     # (letter = 'y')
    print(letter)
```

```python {2-3|4}
name = "Python"
#                ↓
for letter in "Python":     # (letter = 't')
    print(letter)
```

```python {2,4}
name = "Python"
#                ↓
for letter in "Python":     # (letter = 't')
    print("t")
```

```python {2,4}
name = "Python"
#                ↓
for letter in "Python":     # (letter = 't')
    print("t")   # t
```

```python {2,4|2-3}
name = "Python"
#                ↓
for letter in "Python":     # (letter = 't')
    print(letter)
```

```python {2-3|4}
name = "Python"
#                 ↓
for letter in "Python":     # (letter = 'h')
    print(letter)
```

```python {2,4}
name = "Python"
#                 ↓
for letter in "Python":     # (letter = 'h')
    print("h")
```

```python {2,4}
name = "Python"
#                 ↓
for letter in "Python":     # (letter = 'h')
    print("h")   # h
```

```python {2,4|2-3}
name = "Python"
#                 ↓
for letter in "Python":     # (letter = 'h')
    print(letter)
```

```python {2-3|4}
name = "Python"
#                  ↓
for letter in "Python":     # (letter = 'o')
    print(letter)
```

```python {2,4}
name = "Python"
#                  ↓
for letter in "Python":     # (letter = 'o')
    print("o")
```

```python {2,4}
name = "Python"
#                  ↓
for letter in "Python":     # (letter = 'o')
    print("o")   # o
```

```python {2,4|2-3}
name = "Python"
#                  ↓
for letter in "Python":     # (letter = 'o')
    print(letter)
```

```python {2-3|4}
name = "Python"
#                   ↓
for letter in "Python":     # (letter = 'n')
    print(letter)
```

```python {2,4}
name = "Python"
#                   ↓
for letter in "Python":     # (letter = 'n')
    print("n")
```

```python {2,4}
name = "Python"
#                   ↓
for letter in "Python":     # (letter = 'n')
    print("n")   # n
```

```python {2,4|2-3}
name = "Python"
#                   ↓
for letter in "Python":     # (letter = 'n')
    print(letter)
```

```python {2-3}
name = "Python"

for letter in "Python":     # no letters left, loop ends
    print(letter)
```

```python {*}
name = "Python"

for letter in name:
    print(letter)
```
````

---
layout: quote
zoom: 1.2
---

# Counting characters

You can combine loops with conditionals to analyze strings:

```python
word = "Mississippi"
vowel_count = 0

for letter in word:
    if letter.lower() in "aeiou":
        vowel_count += 1

print(f"'{word}' has {vowel_count} vowels")
```

<v-click>

[TRY IT] Try it with your own name. How many vowels does it have?

</v-click>
