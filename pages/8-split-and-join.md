---
layout: quote
---

# Split and join

So far we've been treating strings and lists as separate things. But Python gives you two methods that act as a **bridge** between them — turning a string into a list and back again.


---
layout: quote
---

# Splitting a string with split()

`.split()` breaks a string apart and returns a **list of pieces**.

By default it splits on spaces:

```python
sentence = "I like python and pianos"
words = sentence.split()
print(words)  # ['I', 'like', 'python', 'and', 'pianos']
```


---
layout: quote
---

# Splitting on a specific character

You can also split on a specific character by passing it as an argument:

```python
date = "2026-04-07"
parts = date.split("-")
print(parts)  # ['2026', '04', '07']

csv_row = "Alice,25,London"
fields = csv_row.split(",")
print(fields)  # ['Alice', '25', 'London']
```


---
layout: quote
---

# Exercises: split

**1. Word counter**

```python
sentence = input("Enter a sentence: ")

# Split the sentence into words
# Print the number of words
```

<v-click>

**Solution**

```python
sentence = input("Enter a sentence: ")
words = sentence.split()
print(f"Word count: {len(words)}")
```

</v-click>


---
layout: quote
---

# Joining a list with join()

`.join()` is the **opposite of split** — it takes a list of strings and combines them into one string.

The syntax looks a little unusual at first:

```python
words = ['I', 'like', 'teaching', 'python', 'and', 'playing', 'piano']
sentence = " ".join(words)
print(sentence)  # "I like teaching python and playing piano"
```


---
layout: quote
---

# The separator

The string before `.join()` is the **separator** — it goes between each item:

```python
parts = ['2026', '04', '07']
print("-".join(parts))   # "2026-04-07"
print("/".join(parts))   # "2026/04/07"
print("".join(parts))    # "20260407" (no separator)
```


---
layout: quote
---

# Remember words to sentence?

**Remember** the "words to sentence" exercise from Part 2? You built it manually with a loop. `.join()` is exactly that, built into Python.

```python
# The loop way (you already wrote this)
sentence = ''
for word in words:
    # small problem: adds a space after the last item.
    sentence = sentence + word + ' '

# The join way
sentence = " ".join(words)
```

<v-click>

[QUESTION] What happens if you try to join a list that contains a number? e.g. `" ".join(["age", 25])` — run it and read the error.

</v-click>


---
layout: quote
---

# Exercises: join

**1. Reverse the words in a sentence**

```python
sentence = "Python is really fun to learn"

# Split into words
# Reverse the list
# Join back into a string and print
```

<v-click>

**Solution**

```python
sentence = "Python is really fun to learn"
words = sentence.split()
words.reverse()
print(" ".join(words))  # "learn to fun really is Python"
```

</v-click>


---
layout: quote
---

# Exercises: join

**2. Build a path**

```python
folders = ["users", "junaid", "documents", "projects"]

# Join the folders using "/" as a separator
# Expected: "users/junaid/documents/projects"
```

<v-click>

**Solution**

```python
path = "/".join(folders)
print(path)  # "users/junaid/documents/projects"
```

</v-click>
