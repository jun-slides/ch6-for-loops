---
layout: quote
---

# Exercise: Adding Even numbers

Calculates the total of even numbers generated using the range function


---
layout: quote
---

# Instructions

You are going to write a program that calculates the sum of all the even numbers from 1 to X. If X is 100 then the first even number would be 2 and the last one is 100:

<v-click>

2 + 4 + 6 + 8 + 10 ... + 98 + 100

</v-click>


<v-click>

Example 1

```text
Input: 10
Output: 30
```

</v-click>


<v-click>

Example 2

```text
Input: 52
Output: 702
```

</v-click>

---
layout: quote
---

# Starting code

```python
target = int(input("Enter a number: "))

# Your code below
```


---
layout: quote
---

# Solution 1

```python
target = int(input("Enter a number: "))

even_sum = 0

for number in range(2, target + 1, 2):
    even_sum += number

print(even_sum)
```


---
layout: quote
---

# Solution 2

```python
target = int(input("Enter a number: "))

even_sum = 0
for number in range(1, target + 1):
    if number % 2 == 0:
        even_sum += number

print(even_sum)
```


---
layout: quote
---

# How Solution 1 works

Say the user types 6:

````md magic-move {lines:true}
```python {*|1}
target = int(input("Enter a number: "))

even_sum = 0

for number in range(2, target + 1, 2):
    even_sum += number

print(even_sum)
```

```python {1}
target = int('6')

even_sum = 0

for number in range(2, target + 1, 2):
    even_sum += number

print(even_sum)
```

```python {1|5}
target = 6

even_sum = 0

for number in range(2, target + 1, 2):
    even_sum += number

print(even_sum)
```

```python {5}
target = 6

even_sum = 0

for number in range(2, 6 + 1, 2):
    even_sum += number

print(even_sum)
```

```python {5}
target = 6

even_sum = 0

for number in range(2, 7, 2):
    even_sum += number

print(even_sum)
```

```python {5}
target = 6

even_sum = 0

for number in [2, 4, 6]:
    even_sum += number

print(even_sum)
```

```python {5|6}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 2
    even_sum += number

print(even_sum)
```

```python {6}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 2
    even_sum = 0 + 2

print(even_sum)
```

```python {6|5}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 2
    even_sum = 2

print(even_sum)
```

```python {5|6}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 4
    even_sum = 2

print(even_sum)
```

```python {6}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 4
    even_sum = 2 + 4

print(even_sum)
```

```python {6|5}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 4
    even_sum = 6

print(even_sum)
```

```python {5|6}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 6
    even_sum = 6

print(even_sum)
```

```python {6}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 6
    even_sum = 6 + 6

print(even_sum)
```

```python {6|8}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 6
    even_sum = 12

print(even_sum)
```

```python {8}
target = 6

even_sum = 0

for number in [2, 4, 6]:   # number = 6
    even_sum = 12

print(even_sum)   # 12
```

```python {*}
target = int(input("Enter a number: "))

even_sum = 0

for number in range(2, target + 1, 2):
    even_sum += number

print(even_sum)
```

````