---
layout: quote
---

# Exercise: Calculating Average

Calculates the average height from a list of measurements.


---
layout: quote
zoom: 1.2
---

# Instructions

You have a list of heights in centimeters. Use a loop to add them all up, 
<br>
then divide by the number of items to get the average.

```python
heights = [151, 145, 179, 168]
```

<v-click>

Expected output

```text
Average height: 160.75cm
```

</v-click>



---
layout: quote
zoom: 1.3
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
zoom: 1.3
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

<v-click>

[QUESTION] Can you solve it without relying on the len function?


</v-click>


---
layout: quote
zoom: 1.3
---

# Without the len() function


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
