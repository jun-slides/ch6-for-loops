---
layout: quote
---

# Exercise: 3. Count vowels in each word

For each word in the list, use an inner loop to count how many vowels it contains.


---
layout: quote
---

# Starting code

```python
words = ["python", "programming", "fun", "loops", "nested"]
vowels = ["a", "e", "i", "o", "u"]

# For each word, loop through its characters
# Count how many are in the vowels list
# Print: "python has 1 vowel(s)"
```


---
layout: quote
---

# Solution

```python
words = ["python", "programming", "fun", "loops", "nested"]
vowels = ["a", "e", "i", "o", "u"]

for word in words:
    count = 0
    for char in word:
        if char in vowels:
            count += 1
    print(f"{word} has {count} vowel(s)")
```
