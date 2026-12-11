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

<br>

<v-click> 

### Splitting on a specific character
You can also split on a specific character by passing it as an argument:

</v-click> 

<v-click> 


```python
date = "2026-04-07"
parts = date.split("-")
print(parts)  # ['2026', '04', '07']

csv_row = "Alice,25,London"
fields = csv_row.split(",")
print(fields)  # ['Alice', '25', 'London']
```
</v-click> 


---
layout: quote
---

# Exercise: Word counter

Ask the user to type a sentence and print the number of words in that sentence

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/b82f8fafbaeb?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.2
---

# Exercise: Word counter

**Instructions**

- Ask the user to type a sentence
- Split the sentence into words
- Print the number of words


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

<v-click>

**The separator**

The string before `.join()` is the **separator** — it goes between each item:

</v-click>

<v-click>


```python
parts = ['2026', '04', '07']
print("-".join(parts))   # "2026-04-07"
print("/".join(parts))   # "2026/04/07"
print("".join(parts))    # "20260407" (no separator)
```

</v-click>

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

```

<v-click>

Using `.join()`
```python
# The join way
sentence = " ".join(words)
```

</v-click>

<v-click>

[QUESTION] What happens if you try to join a list that contains a number? e.g. `" ".join(["age", 25])` — run it and read the error.

</v-click>


---
layout: quote
---

# Exercises: join

**Reverse the words in a sentence**

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/15c1bdb046f7?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>

---
layout: quote
---

**Reverse the words in a sentence**

**Instructions**

```python
# Ask the user to type a sentence
# Split into words
# Reverse the list
# Join back into a string and print
```

<v-click>

**Solution**

```python
sentence = input("Enter a sentence: ")
words = sentence.split()
words.reverse()
print()
print(f"Sentence reversed: {' '.join(words)}")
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
