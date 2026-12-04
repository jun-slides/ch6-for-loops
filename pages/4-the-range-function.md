---
layout: quote
---

# The range() function

`range()` is a built-in function that **generates a sequence of numbers**.

<v-click>

It has nothing to do with loops by itself — it just produces a sequence.

</v-click>

<v-click>

You then use a `for` loop to iterate through those numbers, exactly like iterating through a list.

</v-click>


---
layout: quote
---

# What does range() actually produce?

Wrap it in `list()` to peek inside:

```python {*|1|2|3|4}
print(list(range(5)))           # [0, 1, 2, 3, 4]
print(list(range(1, 6)))        # [1, 2, 3, 4, 5]
print(list(range(0, 10, 2)))    # [0, 2, 4, 6, 8]
print(list(range(5, 0, -1)))    # [5, 4, 3, 2, 1]
```

<v-click>

`list()` is just to show you what's inside — you don't need it when using range with a loop.

</v-click>


---
layout: quote
---

# Three forms of range()

<table>
  <thead>
    <tr><th>Form</th><th>What it does</th><th>Examples</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>range(stop)</code></td><td>starts at 0, stops before <code>stop</code></td><td><code>range(5)</code> → <code>[0, 1, 2, 3, 4]</code><br><code>range(10)</code> → <code>[0, 1, 2, ..., 9]</code></td></tr>
    <tr v-click><td><code>range(start, stop)</code></td><td>starts at <code>start</code>, stops before <code>stop</code></td><td><code>range(1, 6)</code> → <code>[1, 2, 3, 4, 5]</code><br><code>range(5, 11)</code> → <code>[5, 6, 7, 8, 9, 10]</code></td></tr>
    <tr v-click><td><code>range(start, stop, step)</code></td><td>every <code>step</code> numbers</td><td><code>range(0, 10, 2)</code> → <code>[0, 2, 4, 6, 8]</code><br><code>range(10, 0, -1)</code> → <code>[10, 9, 8, ..., 1]</code></td></tr>
  </tbody>
</table>


---
layout: quote
---

# Predict before running

Write down what you think each produces, then run it to check:

```python
# 1. list(range(8))
# 2. list(range(2, 9))
# 3. list(range(0, 20, 5))
# 4. list(range(10, 1, -2))
# 5. list(range(1, 10, 3))
```

<v-click>

**Answers**

```python
# 1. [0, 1, 2, 3, 4, 5, 6, 7]
# 2. [2, 3, 4, 5, 6, 7, 8]
# 3. [0, 5, 10, 15]
# 4. [10, 8, 6, 4, 2]
# 5. [1, 4, 7]
```

</v-click>


---
layout: quote
---

# Using range() with for loops

Once you see range() as just a sequence of numbers, using it in a for loop is the same as iterating a list:

```python
# Same as: for i in [0, 1, 2, 3, 4]:
for i in range(5):
    print(i)
```

<v-click>

[PREDICT] What does this print?

</v-click>


---
layout: quote
---

# Countdown

```python
for i in range(5, 0, -1):
    print(i)
print("Blast off! 🚀")
```

<v-click>

[QUESTION] What does the `-1` step do?

</v-click>


---
layout: quote
---

# How the countdown runs

````md magic-move {lines:true}
```python {*|1}
for i in range(5, 0, -1):
    print(i)
print("Blast off! 🚀")
```

```python {1|2}
for i in [5, 4, 3, 2, 1]:
    print(i)
print("Blast off! 🚀")
```

```python {2}
for i in [5, 4, 3, 2, 1]:
    print(5)   # 5
print("Blast off! 🚀")
```

```python {2}
for i in [5, 4, 3, 2, 1]:
    print(4)   # 4
print("Blast off! 🚀")
```

```python {2}
for i in [5, 4, 3, 2, 1]:
    print(3)   # 3
print("Blast off! 🚀")
```

```python {2}
for i in [5, 4, 3, 2, 1]:
    print(2)   # 2
print("Blast off! 🚀")
```

```python {2|3}
for i in [5, 4, 3, 2, 1]:
    print(1)   # 1
print("Blast off! 🚀")
```

```python {3}
for i in [5, 4, 3, 2, 1]:
    print(1)   # 1
print("Blast off! 🚀")   # Blast off! 🚀
```

```python {*}
for i in range(5, 0, -1):
    print(i)
print("Blast off! 🚀")
```

````


---
layout: quote
---

# Sum 1 to 100

```python
total = 0
for number in range(1, 101):
    total += number
print(total)  # 5050
```


---
layout: quote
---

# Building a list of squares

You already know how to build lists by appending inside a loop. When the items are numbers, you can apply maths to generate the list values themselves.

The classic example — a list of square numbers:

```python
squares = []

for value in range(1, 11):
    square = value ** 2
    squares.append(square)

print(squares)  # [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

<v-click>

You can use any formula. Cubes, powers of 2, multiples — the loop handles it.

</v-click>

<v-click>

[TRY IT] Change `value ** 2` to `value ** 3` to get a list of cubes instead.

</v-click>


---
layout: quote
---

# range() repeats an action

range() helps us perform the same operation x number of times.

Here range generates 3 numbers 0, 1, 2, then the for loop takes each number and runs the code for each number. See, we are not using `i` inside the for loop.

```python
for i in range(3):
    print('Hello')
```


---
layout: quote
---

# Using range() to iterate over a list

```python
names = ['Alice', 'Bob', 'Charlie', 'Diana', 'Eric', 'Fred']

for i in range(len(names)):
    name = names[i]
    print(name)
```
