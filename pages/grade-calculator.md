---
layout: quote
---

# Exercise: Grade Calculator for Multiple Students

Loops through a list of scores and converts each to a letter grade using conditionals.


---
layout: quote
---

# Instructions

You have a list of test scores. Loop through each one and convert it to a letter grade using these rules:

<v-clicks>

- 90+ ⇒ A
- 80+ ⇒ B
- 70+ ⇒ C
- 60+ = D
- below 60 = F

</v-clicks>


---
layout: quote
---

# Expected output

```text
=== Class Grades ===
Score: 85 → Grade: B
Score: 92 → Grade: A
Score: 78 → Grade: C
Score: 95 → Grade: A
Score: 67 → Grade: D
Score: 88 → Grade: B
```


---
layout: quote
---

# Starting code

```python
# Step 1: Create list of scores
scores = [85, 92, 78, 95, 67, 88]

print("=== Class Grades ===")
# Step 2: Loop through each score

# Use if/elif/else to determine letter grade
# grading conditionals already provided to keep focus on the loop
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

# Print score and grade
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
scores = [85, 92, 78, 95, 67, 88]
```

```python {3}
scores = [85, 92, 78, 95, 67, 88]

print("=== Class Grades ===")
```

```python {5-15}
scores = [85, 92, 78, 95, 67, 88]

print("=== Class Grades ===")

for score in scores:
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"
```

```python {17}
scores = [85, 92, 78, 95, 67, 88]

print("=== Class Grades ===")

for score in scores:
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    print(f"Score: {score} -> Grade: {grade}")
```

```python {*}
scores = [85, 92, 78, 95, 67, 88]

print("=== Class Grades ===")

for score in scores:
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"

    print(f"Score: {score} -> Grade: {grade}")
```
````


<v-click>

[MODIFY] Count how many A's, B's, etc. (Hint: create counter variables before the loop)

</v-click>
