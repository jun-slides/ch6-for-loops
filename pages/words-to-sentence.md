---
layout: quote
---

# Exercise: Words to sentence

Converts a list of words into a sentence


---
layout: quote
zoom: 1.1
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
zoom: 1.4
---

# Solution animation

````md magic-move {lines:true,duration:500}
```python {*|1|3}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''

for word in words:
    sentence = sentence + word + ' '

print(sentence)
```

```python {3|4-5}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: ''

for word in words:
    sentence = sentence + word + ' '

print(sentence)
```

```python {4-5|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: ''
#             ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'I')
    sentence = sentence + word + ' '

print(sentence)
```

```python {3,6|5,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: ''
#             ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'I')
    sentence = '' + word + ' '

print(sentence)
```

```python {5,6|6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: ''
#             ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'I')
    sentence = '' + 'I' + ' '

print(sentence)
```

```python {6|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: ''
#             ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'I')
    sentence = 'I '

print(sentence)
```

```python {3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I '
#             ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'I')
    sentence = 'I '

print(sentence)
```

```python {3,6|4-5}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I '
#             ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'I')
    sentence = sentence + word + ' '

print(sentence)
```

```python {4-5|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I '
#                   ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'like')
    sentence = sentence + word + ' '

print(sentence)
```

```python {3,6|5,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I '
#                   ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'like')
    sentence = 'I ' + word + ' '

print(sentence)
```

```python {5,6|6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I '
#                   ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'like')
    sentence = 'I ' + 'like' + ' '

print(sentence)
```

```python {6|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I '
#                   ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'like')
    sentence = 'I like '

print(sentence)
```

```python {3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like '
#                   ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'like')
    sentence = 'I like '

print(sentence)
```

```python {3,6|4-5}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like '
#                   ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'like')
    sentence = sentence + word + ' '

print(sentence)
```

```python {4-5|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like '
#                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'to')
    sentence = sentence + word + ' '

print(sentence)
```

```python {3,6|5,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like '
#                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'to')
    sentence = 'I like ' + word + ' '

print(sentence)
```

```python {5,6|6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like '
#                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'to')
    sentence = 'I like ' + 'to' + ' '

print(sentence)
```

```python {6|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like '
#                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'to')
    sentence = 'I like to '

print(sentence)
```

```python {3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to '
#                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'to')
    sentence = 'I like to '

print(sentence)
```

```python {3,6|4-5}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to '
#                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'to')
    sentence = sentence + word + ' '

print(sentence)
```

```python {4-5|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to '
#                                 ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'read')
    sentence = sentence + word + ' '

print(sentence)
```

```python {3,6|5,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to '
#                                 ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'read')
    sentence = 'I like to ' + word + ' '

print(sentence)
```

```python {5,6|6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to '
#                                 ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'read')
    sentence = 'I like to ' + 'read' + ' '

print(sentence)
```

```python {6|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to '
#                                 ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'read')
    sentence = 'I like to read '

print(sentence)
```

```python {3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read '
#                                 ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'read')
    sentence = 'I like to read '

print(sentence)
```

```python {3,6|4-5}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read '
#                                 ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'read')
    sentence = sentence + word + ' '

print(sentence)
```

```python {4-5|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read '
#                                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'books')
    sentence = sentence + word + ' '

print(sentence)
```

```python {3,6|5,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read '
#                                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'books')
    sentence = 'I like to read ' + word + ' '

print(sentence)
```

```python {5,6|6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read '
#                                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'books')
    sentence = 'I like to read ' + 'books' + ' '

print(sentence)
```

```python {6|3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read '
#                                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'books')
    sentence = 'I like to read books '

print(sentence)
```

```python {3,6}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read books '
#                                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'books')
    sentence = 'I like to read books '

print(sentence)
```

```python {3,6|4-5}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read books '
#                                          ⬇️
for word in ['I', 'like', 'to', 'read', 'books']:     # (word = 'books')
    sentence = sentence + word + ' '

print(sentence)
```

```python {4-5|8|3,8}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read books '

for word in ['I', 'like', 'to', 'read', 'books']:     # no words left, loop ends
    sentence = sentence + word + ' '

print(sentence)
```

```python {8}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read books '

for word in ['I', 'like', 'to', 'read', 'books']:     # no words left, loop ends
    sentence = sentence + word + ' '

print('I like to read books ')
```

```python {8}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''     # sentence: 'I like to read books '

for word in ['I', 'like', 'to', 'read', 'books']:     # no words left, loop ends
    sentence = sentence + word + ' '

print('I like to read books ')    # I like to read books
```

```python {*}
words = ['I', 'like', 'to', 'read', 'books']

sentence = ''

for word in words:
    sentence = sentence + word + ' '

print(sentence)
```
````

<v-click>

[QUESTION] Can you spot a problem with the solution?

</v-click>

