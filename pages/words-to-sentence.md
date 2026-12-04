---
layout: quote
---

# Exercise: Words to sentence

Converts a list of words into a sentence


---
layout: quote
---

# Instructions

You are given a list of words, your goal is to join these words together and print the final result.


<v-click>


Starting code

```python
words = ['I', 'like', 'to', 'read', 'books', 'and', 'practice', 'python']
```

</v-click>


<v-click>

Expected output

```text
I like to read books and practice python
```

</v-click>


<v-click>

**Hint:** You will loop through the words and concatenate each of them one by one to get the complete sentence

</v-click>



---
layout: quote
---

# Solution

```python
words = ['I', 'like', 'to', 'read', 'books', 'and', 'practice', 'python']

sentence = ''
for word in words:
    sentence = sentence + word + ' '

print(sentence)
```


<v-click>

[QUESTION] Can you spot a problem with the solution?

</v-click>

<v-click>

**Answer:** It adds a space after the last word as well which we most probably don't want.

</v-click>
