---
layout: quote
---

# Iterating over strings

Remember from the lists chapter — strings and lists are both **sequences**. That means you can loop through a string just like a list, one character at a time.

```python
name = "Python"

for letter in name:
    print(letter)
```

<v-click>

[PREDICT] What will this print?

</v-click>

<v-click>

Each letter on its own line:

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
---

# How the string loop runs

````md magic-move {lines:true}
```python {*|3}
name = "Python"

for letter in name:
    print(letter)
```

```python {3|4}
name = "Python"

for letter in "Python":
    print(letter)
```

```python {4}
name = "Python"

for letter in "Python":
    print("P")   # P
```

```python {4}
name = "Python"

for letter in "Python":
    print("y")   # y
```

```python {4}
name = "Python"

for letter in "Python":
    print("t")   # t
```

```python {4}
name = "Python"

for letter in "Python":
    print("h")   # h
```

```python {4}
name = "Python"

for letter in "Python":
    print("o")   # o
```

```python {4}
name = "Python"

for letter in "Python":
    print("n")   # n
```

```python {*}
name = "Python"

for letter in name:
    print(letter)
```

````


---
layout: quote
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
