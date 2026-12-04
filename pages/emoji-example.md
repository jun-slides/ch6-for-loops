---
layout: quote
---

# The emoji problem, solved

And remember the emoji problem? A loop solves it beautifully:

```python
message = "I love coding and eating pizza with friends"

replacements = [
    ["love", "❤️"],
    ["coding", "💻"],
    ["pizza", "🍕"],
    ["friends", "👫"]
]

for pair in replacements:
    message = message.replace(pair[0], pair[1])

print(message)
```

<v-click>

Now you can add 50 replacements and the loop handles it — no extra lines of code needed.

</v-click>

<v-click>

[TRY IT] Add more word/emoji pairs to the list and run it.

</v-click>
