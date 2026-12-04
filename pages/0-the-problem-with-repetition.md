---
layout: quote
---

# The problem with repetition

Imagine you have a list of students and want to greet each one:

```python
students = ["Alice", "Bob", "Charlie", "Diana", "Eric"]
print(f"Hello {students[0]}!")
print(f"Hello {students[1]}!")
print(f"Hello {students[2]}!")
print(f"Hello {students[3]}!")
print(f"Hello {students[4]}!")
```

<v-click>

What if you had 30 students? 300? That's a lot of copying and pasting.

</v-click>


---
layout: quote
---

# The same problem again

Remember how we replaced words with emoji in a previous lesson?

```python
message = "I love coding and eating pizza with friends"
message = message.replace("love", "❤️")
message = message.replace("pizza", "🍕")
message = message.replace("friends", "👫")
print(message)
```

<v-click>

What if you had 20 words to replace? 50?

</v-click>

<v-click>

There has to be a better way — and there is.

</v-click>
