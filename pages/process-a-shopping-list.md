---
layout: quote
---

# Exercise: Process a Shopping List

Loops through a shopping list and prints each item with a number, then shows total count.


---
layout: quote
---

# Instructions

<v-click>

Loop through a shopping list and print each item with a numbered counter. 
<br>
At the end, show the total number of items.

```python
shopping = ["milk", "bread", "eggs", "cheese", "apples"]
```

</v-click>


<v-click>


**Expected output**

```text
=== Shopping List ===
1. milk
2. bread
3. eggs
4. cheese
5. apples

Total items: 5
```

</v-click>


---
layout: quote
zoom: 1.2
---

# Starting code

```python
# Step 1: Create a shopping list
shopping = ["milk", "bread", "eggs", "cheese", "apples"]

print("=== Shopping List ===")

# Step 2: Initialize item_number to 1
item_number = 1

# Step 3: Loop through each item in shopping
# Print the number and item
# Increment item_number

# Step 4: Print total items using len()
```


---
layout: quote
zoom: 1.2
---

# Solution

````md magic-move {lines:true}
```python {*}
shopping = ["milk", "bread", "eggs", "cheese", "apples"]
```

```python {3-4}
shopping = ["milk", "bread", "eggs", "cheese", "apples"]

print("=== Shopping List ===")
item_number = 1
```

```python {6-8}
shopping = ["milk", "bread", "eggs", "cheese", "apples"]

print("=== Shopping List ===")
item_number = 1

for item in shopping:
    print(f"{item_number}. {item}")
    item_number = item_number + 1
```

```python {10-11}
shopping = ["milk", "bread", "eggs", "cheese", "apples"]

print("=== Shopping List ===")
item_number = 1

for item in shopping:
    print(f"{item_number}. {item}")
    item_number = item_number + 1

print()
print(f"Total items: {len(shopping)}")
```

```python {*}
shopping = ["milk", "bread", "eggs", "cheese", "apples"]

print("=== Shopping List ===")
item_number = 1

for item in shopping:
    print(f"{item_number}. {item}")
    item_number = item_number + 1

print()
print(f"Total items: {len(shopping)}")
```
````


