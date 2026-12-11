---
layout: quote
---

# Exercise: 1. Full multiplication table


Print a 5×10 multiplication table. Each row should show all 10 products on one line, separated by spaces.

<v-click>

**Expected output**

```text
1 2 3 4 5 6 7 8 9 10 
2 4 6 8 10 12 14 16 18 20 
3 6 9 12 15 18 21 24 27 30 
4 8 12 16 20 24 28 32 36 40 
5 10 15 20 25 30 35 40 45 50 
```

</v-click>

---
layout: quote
---

# Exercise: 1. Full multiplication table


**Starting code**

```python
# Outer loop: rows 1 to 5
# Inner loop: columns 1 to 10
# Print row * col using end=" " to stay on the same line
# After the inner loop, call print() to move to the next line
```

<v-click>

**Solution**

```python
for i in range(1, 6):
    for j in range(1, 11):
        print(i * j, end=' ')
    print()
```

</v-click>

<v-click>

[QUESTION] How to left pad the numbers with zeros so they line up

</v-click>

<v-click>
[MODIFY] ask user to enter the row and column count of the table.
</v-click>
