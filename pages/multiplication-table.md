---
layout: quote
---

# Exercise: Multiplication Table

Generates a multiplication table for any number using range().

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/cdc594d49c85?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

- Ask the user which number's multiplication table they want to see. Then loop from 1 to 10 and print each equation.

</v-clicks>

<v-click>

**Example input:** 5



**Expected output**

```text
=== 5 Times Table ===
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50
```

</v-click>


---
layout: quote
---

# Starting code

```python
# Step 1: Ask which multiplication table to show

# Step 2: Print header

# Step 3: Loop from 1 to 10 using range(1, 11)
# Calculate result (number * i)
# Print the equation
```


---
layout: quote
---

# Solution

```python
number = int(input("Which multiplication table? "))

print(f"=== {number} Times Table ===")

for i in range(1, 11):
    result = number * i
    print(f"{number} x {i} = {result}")
```


---
layout: quote
---

# How each line is built

Say the user types 5:

````md magic-move {lines:true}
```python {*|1}
number = int(input("Which multiplication table? "))

for i in range(1, 11):
    result = number * i
    print(f"{number} x {i} = {result}")
```

```python {1}
number = int('5')

for i in range(1, 11):
    result = number * i
    print(f"{number} x {i} = {result}")
```

```python {1|3}
number = 5

for i in range(1, 11):
    result = number * i
    print(f"{number} x {i} = {result}")
```

```python {3|4}
number = 5

for i in range(1, 11):   # i = 1
    result = number * i
    print(f"{number} x {i} = {result}")
```

```python {4}
number = 5

for i in range(1, 11):   # i = 1
    result = 5 * 1
    print(f"{number} x {i} = {result}")
```

```python {4|5}
number = 5

for i in range(1, 11):   # i = 1
    result = 5
    print(f"{number} x {i} = {result}")
```

```python {5|3}
number = 5

for i in range(1, 11):   # i = 1
    result = 5
    print(f"5 x 1 = 5")
```

```python {3|4}
number = 5

for i in range(1, 11):   # i = 2
    result = 5
    print(f"5 x 1 = 5")
```

```python {4}
number = 5

for i in range(1, 11):   # i = 2
    result = 5 * 2
    print(f"5 x 1 = 5")
```

```python {4|5}
number = 5

for i in range(1, 11):   # i = 2
    result = 10
    print(f"5 x 1 = 5")
```

```python {5}
number = 5

for i in range(1, 11):   # i = 2
    result = 10
    print(f"5 x 2 = 10")
```

```python {*}
number = int(input("Which multiplication table? "))

for i in range(1, 11):
    result = number * i
    print(f"{number} x {i} = {result}")
```

````
