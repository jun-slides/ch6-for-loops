---
layout: quote
---

# The range() function

`range()` is a built-in function that **generates a sequence of numbers**.


<v-click>

You then use a `for` loop to iterate through those numbers, exactly like iterating through a list.

</v-click>


---
layout: quote
zoom: 1.1
---

# What does range() actually produce?

Wrap it in `list()` to peek inside:

```python {*|1|2|3|4|*}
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
zoom: 0.9
---

# Three forms of range()

<table>
  <thead>
    <tr><th>Form</th><th>What it does</th><th>Examples</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>range(stop)</code></td><td>starts at 0, stops before <code>stop</code></td><td><code>range(5)</code> → <code>[0, 1, 2, 3, 4]</code></td></tr>
    <tr v-click><td><code>range(start, stop)</code></td><td>starts at <code>start</code>, stops before <code>stop</code></td><td><code>range(1, 6)</code> → <code>[1, 2, 3, 4, 5]</code></td></tr>
    <tr v-click><td><code>range(start, stop, step)</code></td><td>every <code>step</code> numbers</td><td><code>range(0, 10, 2)</code> → <code>[0, 2, 4, 6, 8]</code></td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 1.2
---

# Predict before running

Write down what you think each produces, then run it to check:

```python {lines:true}
range(8)
range(2, 9)
range(0, 20, 5)
range(10, 1, -2)
range(1, 10, 3)
```

<v-click>

**Answers**

```python
[0, 1, 2, 3, 4, 5, 6, 7]
[2, 3, 4, 5, 6, 7, 8]
[0, 5, 10, 15]
[10, 8, 6, 4, 2]
[1, 4, 7]
```

</v-click>


---
layout: quote
zoom: 1.3
---

# Using range() with for loops

Once you see range() as just a sequence of numbers, using it in a for loop is the same as iterating a list:

```python
# Same as: for i in [0, 1, 2, 3, 4]:
for i in range(5):
    print(i)
```



---
layout: quote
zoom: 1.3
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
zoom: 1.3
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
zoom: 1.3
---

# Sum 1 to 100
Another example of using the range() function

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



---
layout: quote
zoom: 1.2
---

# range() repeats an action

range() helps us perform the same operation x number of times.


```python
for i in range(3):
    print('Hello')
```

<v-click>

Output

```text
Hello
Hello
Hello
```

</v-click>


<v-click>

Here range generates 3 numbers 0, 1, 2, then the for loop takes each number and runs the code for each number. See, we are not using `i` inside the for loop.

</v-click>


---
layout: quote
zoom: 1.2
---

# Using range() to iterate over a list

````md magic-move {lines:true}
```python {*|4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']


for i in range(len(names)):
    name = names[i]
    print(name)
```

```python {4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']


for i in range(len(['Alice', 'Bob', 'Charlie', 'Diana'])):
    name = names[i]
    print(name)
```

```python {4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']


for i in range(4):
    name = names[i]
    print(name)
```

```python {4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']


for i in [0, 1, 2, 3]:
    name = names[i]
    print(name)
```

```python {3-4|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = names[i]
    print(name)
```

```python {5|1,5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = names[0]
    print(name)
```

```python {5|5-6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = 'Alice'
    print(name)
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = 'Alice'
    print('Alice')
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = 'Alice'
    print('Alice')   # Alice
```

```python {6|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = 'Alice'
    print(name)
```

```python {5|3-4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#        ⬇️
for i in [0, 1, 2, 3]:     # (i = 0)
    name = names[i]
    print(name)
```

```python {3-4|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = names[i]
    print(name)
```

```python {5|1,5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = names[1]
    print(name)
```

```python {5|5-6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = 'Bob'
    print(name)
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = 'Bob'
    print('Bob')
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = 'Bob'
    print('Bob')   # Bob
```

```python {6|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = 'Bob'
    print(name)
```

```python {5|3-4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#           ⬇️
for i in [0, 1, 2, 3]:     # (i = 1)
    name = names[i]
    print(name)
```

```python {3-4|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = names[i]
    print(name)
```

```python {5|1,5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = names[2]
    print(name)
```

```python {5|5-6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = 'Charlie'
    print(name)
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = 'Charlie'
    print('Charlie')
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = 'Charlie'
    print('Charlie')   # Charlie
```

```python {6|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = 'Charlie'
    print(name)
```

```python {5|3-4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#              ⬇️
for i in [0, 1, 2, 3]:     # (i = 2)
    name = names[i]
    print(name)
```

```python {3-4|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = names[i]
    print(name)
```

```python {5|1,5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = names[3]
    print(name)
```

```python {5|5-6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = 'Diana'
    print(name)
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = 'Diana'
    print('Diana')
```

```python {6}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = 'Diana'
    print('Diana')   # Diana
```

```python {6|5}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = 'Diana'
    print(name)
```

```python {5|3-4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']

#                 ⬇️
for i in [0, 1, 2, 3]:     # (i = 3)
    name = names[i]
    print(name)
```

```python {3-4}
names = ['Alice', 'Bob', 'Charlie', 'Diana']


for i in [0, 1, 2, 3]:     # no indexes left, loop ends
    name = names[i]
    print(name)
```

```python {*}
names = ['Alice', 'Bob', 'Charlie', 'Diana']


for i in range(len(names)):
    name = names[i]
    print(name)
```
````