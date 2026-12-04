---
layout: quote
---

# Exercise: Calculating Average

Calculates the average height from a list of measurements.


---
layout: quote
---

# Instructions

<v-clicks>

- You have a list of heights in centimeters. Use a loop to add them all up, then divide by the number of items to get the average.

</v-clicks>


Expected output

```text
Average height: 160.75cm
```


---
layout: quote
---

# Starting code

```python
heights = [151, 145, 179, 168]

# Step 1: Create a variable called total, set it to 0

# Step 2: Loop through each height and add it to total

# Step 3: Calculate the average (total divided by number of items)

# Step 4: Print the average
```


---
layout: quote
---

# Solution

```python
heights = [151, 145, 179, 168]
total = 0

for height in heights:
    total += height

average = total / len(heights)
print(f"Average height: {average}cm")  # 160.75
```


---
layout: quote
---

# Without len()

[QUESTION] Can you solve it without relying on the len function?

<v-click>

**Answer**

```python
heights = [151, 145, 179, 168]
total = 0
count = 0

for height in heights:
    total += height
    count += 1

average = total / count
print(f"Average height: {average}cm")  # 160.75
```

</v-click>