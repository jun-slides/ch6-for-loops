---
layout: quote
---

# Exercise: 3. Count vowels in each word

For each word in the list, use an inner loop to count how many vowels it contains.

**Given list**
```python
words = ["python", "programming", "fun", "loops", "nested"]
```

<v-click>

**Expected output**
```
python has 1 vowel(s)
programming has 3 vowel(s)
fun has 1 vowel(s)
loops has 2 vowel(s)
nested has 2 vowel(s)
```

</v-click>

---
layout: quote
---

# Exercise: 3. Count vowels in each word


**Starting code**

```python
words = ["python", "programming", "fun", "loops", "nested"]

# For each word, loop through its characters
# Count how many are in the vowels list
# Print: "python has 1 vowel(s)"
```

<v-click>

**Solution**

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


</v-click>