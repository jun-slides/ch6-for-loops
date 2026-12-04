---
layout: quote
---

# Avoiding code duplication with loops

Below are some good examples of how you would use for loops in real life to clean up your code and avoid code duplication.


---
layout: quote
---

# Exercise: Emoji Translator

Takes a sentence and replaces multiple words with emoji using a loop.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/64bef09baf30?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.8
---

# Starting code

```python
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐶"],
    ["cat", "😸"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

message = input("Enter a sentence: ")
print()

# Loop through each pair in replacements
# Replace the word with the emoji in the message

# Print the result
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐶"],
    ["cat", "😸"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]
```

```python {14-15}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐶"],
    ["cat", "😸"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

message = input("Enter a sentence: ")
print()
```

```python {17-18}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐶"],
    ["cat", "😸"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

message = input("Enter a sentence: ")
print()

for pair in replacements:
    message = message.replace(pair[0], pair[1])
```

```python {20}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐶"],
    ["cat", "😸"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

message = input("Enter a sentence: ")
print()

for pair in replacements:
    message = message.replace(pair[0], pair[1])

print(f"{message}")
```

```python {*}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐶"],
    ["cat", "😸"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

message = input("Enter a sentence: ")
print()

for pair in replacements:
    message = message.replace(pair[0], pair[1])

print(f"{message}")
```
````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Type "I love my dog and cat" and see what happens!

</v-click>

<v-click>

[MODIFY] Add more word/emoji pairs to the list.

</v-click>


---
layout: quote
---

# Slightly improved version

In the previous version it is not doing exact word replacement.

<v-click>

It will replace cats with 😸s — even worse, it will convert concatenation to con😸enation, because there's a 'cat' in the word.

</v-click>

<v-click>

How do we solve this problem? Nested loops and exact string comparison using `==` is one simple way to do it.

</v-click>


---
layout: quote
zoom: 0.7
---

# Solution (improved)

````md magic-move {lines:true}
```python {*}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐕"],
    ["cat", "🐈"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]
```

```python {14-16}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐕"],
    ["cat", "🐈"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

sentence = 'concatenation and interpolation are examples of fancy words meaning simple things'
words = sentence.split()
translated = ''
```

```python {18-24}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐕"],
    ["cat", "🐈"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

sentence = 'concatenation and interpolation are examples of fancy words meaning simple things'
words = sentence.split()
translated = ''

for word in words:
    match_found = False
    for pair in replacements:
        emoji_word, emoji_symbol = pair
        if word == emoji_word:
            match_found = True
            break
```

```python {26-29}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐕"],
    ["cat", "🐈"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

sentence = 'concatenation and interpolation are examples of fancy words meaning simple things'
words = sentence.split()
translated = ''

for word in words:
    match_found = False
    for pair in replacements:
        emoji_word, emoji_symbol = pair
        if word == emoji_word:
            match_found = True
            break

    if match_found:
        translated += emoji_symbol + ' '
    else:
        translated += word + ' '
```

```python {31}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐕"],
    ["cat", "🐈"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

sentence = 'concatenation and interpolation are examples of fancy words meaning simple things'
words = sentence.split()
translated = ''

for word in words:
    match_found = False
    for pair in replacements:
        emoji_word, emoji_symbol = pair
        if word == emoji_word:
            match_found = True
            break

    if match_found:
        translated += emoji_symbol + ' '
    else:
        translated += word + ' '

print(translated)
```

```python {*}
replacements = [
    ["happy", "😊"],
    ["sad", "😢"],
    ["love", "❤️"],
    ["dog", "🐕"],
    ["cat", "🐈"],
    ["sun", "☀️"],
    ["rain", "🌧️"],
    ["food", "🍔"],
    ["music", "🎵"],
    ["fire", "🔥"]
]

sentence = 'concatenation and interpolation are examples of fancy words meaning simple things'
words = sentence.split()
translated = ''

for word in words:
    match_found = False
    for pair in replacements:
        emoji_word, emoji_symbol = pair
        if word == emoji_word:
            match_found = True
            break

    if match_found:
        translated += emoji_symbol + ' '
    else:
        translated += word + ' '

print(translated)
```
````
