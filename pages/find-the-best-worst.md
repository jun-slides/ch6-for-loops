---
layout: quote
---

# Exercise: Find the Best/Worst

Finds the highest and lowest values in a list — starting simple with just one, then combining both in a single loop.


---
layout: quote
---

# Part A: Find the Maximum

Loop through a list of temperatures and find the highest one. 

**Given Temperatures list**
```python
temperatures = [72, 68, 75, 80, 65, 77, 82]
```

<br>

<v-click>

Expected output
```text
Highest: 82°F
```

</v-click>

---
layout: quote
zoom: 1.3
---

# Starting code

```python
temperatures = [72, 68, 75, 80, 65, 77, 82]

# Initialize a variable to store the highest value


# Loop through each temp
# If temp > highest, update highest

# Print the result
```


---
layout: quote
zoom: 1.1
---

# Solution

````md magic-move {lines:true}
```python {*}
temperatures = [72, 68, 75, 80, 65, 77, 82]
```

```python {3}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]
```

```python {5-7}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp
```

```python {9-10}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp

print(f"Temperatures: {temperatures}")
print(f"Highest: {highest}°F")
```

```python {*}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp

print(f"Temperatures: {temperatures}")
print(f"Highest: {highest}°F")
```
````

<v-click>

[QUESTION] Why do we start with `highest = temperatures[0]` instead of `highest = 0`?

</v-click>

<v-click>

[TRY IT] Change the temperatures and verify it still works.

</v-click>



---
layout: quote
zoom: 1.3
---

# How the highest value is found

Trace with a shorter list:

````md magic-move {lines:true}
```python {*|2}
temperatures = [72, 68, 75]
highest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {2|4}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:
    if temp > highest:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {4|5}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 72
    if temp > highest:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {5}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 72
    if 72 > 72:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {5|4}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 72
    if False:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {4|5}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 68
    if False:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {5}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 68
    if 68 > 72:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {5|4}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 68
    if False:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {4|5}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 75
    if False:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {5}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 75
    if 75 > 72:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {5|6}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 75
    if True:
        highest = temp

print(f"Highest: {highest}°F")
```

```python {6|8}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 75
    if True:
        highest = 75

print(f"Highest: {highest}°F")
```

```python {8}
temperatures = [72, 68, 75]
highest = 72

for temp in temperatures:   # temp = 75
    if True:
        highest = 75

print(f"Highest: 75°F")
```

```python {*}
temperatures = [72, 68, 75]
highest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp

print(f"Highest: {highest}°F")
```

````



---
layout: quote
---

# Part B: Find the Minimum


Same idea — now find the lowest temperature.

**Given temperatures list**
```python
temperatures = [72, 68, 75, 80, 65, 77, 82]

```


<v-click>

**Expected output**

```text
Lowest: 65°F
```

</v-click>


---
layout: quote
zoom: 1.3
---

# Starting code

```python
temperatures = [72, 68, 75, 80, 65, 77, 82]

# Initialize lowest to the first element
lowest = temperatures[0]

# Loop through each temp
# If temp < lowest, update lowest

# Print the result
```


---
layout: quote
zoom: 1.3
---

# Solution

````md magic-move {lines:true}
```python {*}
temperatures = [72, 68, 75, 80, 65, 77, 82]
```

```python {3}
temperatures = [72, 68, 75, 80, 65, 77, 82]

lowest = temperatures[0]
```

```python {5-7}
temperatures = [72, 68, 75, 80, 65, 77, 82]

lowest = temperatures[0]

for temp in temperatures:
    if temp < lowest:
        lowest = temp
```

```python {9-10}
temperatures = [72, 68, 75, 80, 65, 77, 82]

lowest = temperatures[0]

for temp in temperatures:
    if temp < lowest:
        lowest = temp

print(f"Temperatures: {temperatures}")
print(f"Lowest: {lowest}°F")
```

```python {*}
temperatures = [72, 68, 75, 80, 65, 77, 82]

lowest = temperatures[0]

for temp in temperatures:
    if temp < lowest:
        lowest = temp

print(f"Temperatures: {temperatures}")
print(f"Lowest: {lowest}°F")
```
````

<v-click>

[TRY IT] Change the temperatures and verify it still works.

</v-click>


---
layout: quote
---

# Part C: Both in One Loop

Now let's combine both — tracking highest and lowest in a single pass. Notice you only need to loop once to find both.

<v-click>
Track both the highest and lowest temperature in one loop. Use two separate `if` statements.
</v-click>


<v-click>

**Given temperatures list**
```python
temperatures = [72, 68, 75, 80, 65, 77, 82]
```

</v-click>


<v-click>

**Expected output**
```text
Highest: 82°F
Lowest: 65°F
```

</v-click>

---
layout: quote
zoom: 1.3
---

# Starting code

```python
temperatures = [72, 68, 75, 80, 65, 77, 82]

# Initialize both to the first element
highest = temperatures[0]
lowest = temperatures[0]

# Loop through each temp
# Update highest if temp is bigger
# Update lowest if temp is smaller

# Print both results
```


---
layout: quote
zoom: 1.3
---

# Solution

````md magic-move {lines:true}
```python {*}
temperatures = [72, 68, 75, 80, 65, 77, 82]
```

```python {3-4}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]
lowest = temperatures[0]
```

```python {6-10}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]
lowest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp
    if temp < lowest:
        lowest = temp
```

```python {12-14}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]
lowest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp
    if temp < lowest:
        lowest = temp

print(f"This week's temperatures: {temperatures}")
print(f"Highest: {highest}°F")
print(f"Lowest: {lowest}°F")
```

```python {*}
temperatures = [72, 68, 75, 80, 65, 77, 82]

highest = temperatures[0]
lowest = temperatures[0]

for temp in temperatures:
    if temp > highest:
        highest = temp
    if temp < lowest:
        lowest = temp

print(f"This week's temperatures: {temperatures}")
print(f"Highest: {highest}°F")
print(f"Lowest: {lowest}°F")
```
````
