---
layout: quote
zoom: 1.2
---

# Loops with numbers

Loops work exactly the same way with numbers as they do with strings — you're still going item by item through a list.

<v-click>

But numeric lists unlock a new class of problems: accumulating totals, finding the highest or lowest value, converting units, and comparing values.

</v-click>


---
layout: quote
zoom: 1.2
---

# The accumulator pattern

The pattern you'll use most often is the **accumulator**: start a variable at zero, then add to it on each iteration:

```python
scores = [85, 92, 78, 90, 88]
total = 0

for score in scores:
    total += score

print(f"Total: {total}")
```

---
layout: quote
zoom: 1.2
---

# How it works

Same loop with three scores:

````md magic-move {lines:true,duration:500}
```python {*|1|2}
scores = [85, 92, 78]
total = 0

for score in scores:
    total += score

print(f"Total: {total}")
```

```python {2|3-4}
scores = [85, 92, 78]
total = 0     # total: 0

for score in scores:
    total += score

print(f"Total: {total}")
```

```python {3-4|5}
scores = [85, 92, 78]
total = 0     # total: 0
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total += score

print(f"Total: {total}")
```

```python {5|2,5}
scores = [85, 92, 78]
total = 0     # total: 0
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total = total + score

print(f"Total: {total}")
```

```python {2,5|3-5}
scores = [85, 92, 78]
total = 0     # total: 0
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total = 0 + score

print(f"Total: {total}")
```

```python {3-5|5}
scores = [85, 92, 78]
total = 0     # total: 0
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total = 0 + 85

print(f"Total: {total}")
```

```python {5|2,5}
scores = [85, 92, 78]
total = 0     # total: 0
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total = 85

print(f"Total: {total}")
```

```python {2,5}
scores = [85, 92, 78]
total = 0     # total: 85
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total = 85

print(f"Total: {total}")
```

```python {2,5|3-4}
scores = [85, 92, 78]
total = 0     # total: 85
#             ⬇️
for score in [85, 92, 78]:     # (score = 85)
    total += score

print(f"Total: {total}")
```

```python {3-4|5}
scores = [85, 92, 78]
total = 0     # total: 85
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total += score

print(f"Total: {total}")
```

```python {5|2,5}
scores = [85, 92, 78]
total = 0     # total: 85
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total = total + score

print(f"Total: {total}")
```

```python {2,5|3-5}
scores = [85, 92, 78]
total = 0     # total: 85
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total = 85 + score

print(f"Total: {total}")
```

```python {3-5|5}
scores = [85, 92, 78]
total = 0     # total: 85
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total = 85 + 92

print(f"Total: {total}")
```

```python {5|2,5}
scores = [85, 92, 78]
total = 0     # total: 85
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total = 177

print(f"Total: {total}")
```

```python {2,5}
scores = [85, 92, 78]
total = 0     # total: 177
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total = 177

print(f"Total: {total}")
```

```python {2,5|3-4}
scores = [85, 92, 78]
total = 0     # total: 177
#                 ⬇️
for score in [85, 92, 78]:     # (score = 92)
    total += score

print(f"Total: {total}")
```

```python {3-4|5}
scores = [85, 92, 78]
total = 0     # total: 177
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total += score

print(f"Total: {total}")
```

```python {5|2,5}
scores = [85, 92, 78]
total = 0     # total: 177
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total = total + score

print(f"Total: {total}")
```

```python {2,5|3-5}
scores = [85, 92, 78]
total = 0     # total: 177
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total = 177 + score

print(f"Total: {total}")
```

```python {3-5|5}
scores = [85, 92, 78]
total = 0     # total: 177
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total = 177 + 78

print(f"Total: {total}")
```

```python {5|2,5}
scores = [85, 92, 78]
total = 0     # total: 177
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total = 255

print(f"Total: {total}")
```

```python {2,5}
scores = [85, 92, 78]
total = 0     # total: 255
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total = 255

print(f"Total: {total}")
```

```python {2,5|3-4}
scores = [85, 92, 78]
total = 0     # total: 255
#                     ⬇️
for score in [85, 92, 78]:     # (score = 78)
    total += score

print(f"Total: {total}")
```

```python {3-4|7|2,7}
scores = [85, 92, 78]
total = 0     # total: 255

for score in [85, 92, 78]:     # no scores left, loop ends
    total += score

print(f"Total: {total}")
```

```python {7}
scores = [85, 92, 78]
total = 0     # total: 255

for score in [85, 92, 78]:     # no scores left, loop ends
    total += score

print("Total: 255")
```

```python {7}
scores = [85, 92, 78]
total = 0     # total: 255

for score in [85, 92, 78]:     # no scores left, loop ends
    total += score

print("Total: 255")   # Total: 255
```

```python {*}
scores = [85, 92, 78]
total = 0

for score in scores:
    total += score

print(f"Total: {total}")
```
````