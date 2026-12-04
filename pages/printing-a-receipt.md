---
layout: quote
---

# Exercise: Printing a Receipt

Prints a formatted receipt using nested lists to keep item names and prices together.


---
layout: quote
---

# Instructions

Instead of keeping items and prices in separate lists (which can easily get out of sync), use **nested lists** where each item is `[name, price]`:

<v-clicks>

1. Create a list of items, where each item is `["name", price]`
2. Loop through the items and print each one formatted nicely
3. Keep adding the price to total
4. Finally print total

</v-clicks>


---
layout: quote
---

# Expected output

```text
======================
      RECEIPT
======================
Coffee     |  $4.50
Sandwich   |  $8.99
Cookie     |  $2.50
Water      |  $1.50
----------------------
Total           $17.49
```


---
layout: quote
zoom: 0.9
---

# Starting code

```python
# Each item is [name, price] — kept together so they can't get out of sync
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]

print("=" * 30)
print("       RECEIPT")
print("=" * 30)

total = 0

# Loop through each item in the menu
    # Get the name (item[0]) and price (item[1])
    # Print them formatted and add to total

# Print the total
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]
```

```python {8-10}
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]

print("=" * 22)
print("      RECEIPT")
print("=" * 22)
```

```python {12}
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]

print("=" * 22)
print("      RECEIPT")
print("=" * 22)

total = 0
```

```python {14-18}
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]

print("=" * 22)
print("      RECEIPT")
print("=" * 22)

total = 0

for item in menu:
    name = item[0]
    price = item[1]
    print(f"{name:<12} ${price:.2f}")
    total += price
```

```python {20-21}
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]

print("=" * 22)
print("      RECEIPT")
print("=" * 22)

total = 0

for item in menu:
    name = item[0]
    price = item[1]
    print(f"{name:<12} ${price:.2f}")
    total += price

print("-" * 22)
print(f"{'Total':<15} ${total:.2f}")
```

```python {*}
menu = [
    ["Coffee", 4.50],
    ["Sandwich", 8.99],
    ["Cookie", 2.50],
    ["Water", 1.50]
]

print("=" * 22)
print("      RECEIPT")
print("=" * 22)

total = 0

for item in menu:
    name = item[0]
    price = item[1]
    print(f"{name:<12} ${price:.2f}")
    total += price

print("-" * 22)
print(f"{'Total':<15} ${total:.2f}")
```
````


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] Add a quantity to each item `[name, price, quantity]` and calculate item totals.

</v-click>


---
layout: quote
---

# Slightly more advanced example

Now prints quantity and price for the quantity bought.

<v-click>

Extend the previous example to print the quantity and total for each quantity. This time the list also contains the quantity for each item in the starting code.

</v-click>


---
layout: quote
---

# Expected output

```text
================================
            RECEIPT
================================
Coffee    | 3x | $4.50 | $13.50
Sandwich  | 4x | $8.99 | $35.96
Cookie    | 2x | $2.50 | $5.00
Water     | 1x | $1.50 | $1.50
--------------------------------
Total                   $55.96
```


---
layout: quote
---

# Starting code

```python
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]

print("=" * 32)
print("            RECEIPT")
print("=" * 32)
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]
```

```python {8-10}
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]

print("=" * 32)
print("            RECEIPT")
print("=" * 32)
```

```python {12}
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]

print("=" * 32)
print("            RECEIPT")
print("=" * 32)

total = 0
```

```python {14-20}
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]

print("=" * 32)
print("            RECEIPT")
print("=" * 32)

total = 0

for item in menu:
    name = item[0]
    price = item[1]
    quantity = item[2]
    item_total = price * quantity
    print(f"{name:<9} | {quantity}x | ${price:.2f} | ${item_total:.2f}")
    total += item_total
```

```python {22-23}
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]

print("=" * 32)
print("            RECEIPT")
print("=" * 32)

total = 0

for item in menu:
    name = item[0]
    price = item[1]
    quantity = item[2]
    item_total = price * quantity
    print(f"{name:<9} | {quantity}x | ${price:.2f} | ${item_total:.2f}")
    total += item_total

print("-" * 32)
print(f"{'Total':<22} ${total:.2f}")
```

```python {*}
menu = [
    ["Coffee", 4.50, 3],
    ["Sandwich", 8.99, 4],
    ["Cookie", 2.50, 2],
    ["Water", 1.50, 1]
]

print("=" * 32)
print("            RECEIPT")
print("=" * 32)

total = 0

for item in menu:
    name = item[0]
    price = item[1]
    quantity = item[2]
    item_total = price * quantity
    print(f"{name:<9} | {quantity}x | ${price:.2f} | ${item_total:.2f}")
    total += item_total

print("-" * 32)
print(f"{'Total':<22} ${total:.2f}")
```
````
