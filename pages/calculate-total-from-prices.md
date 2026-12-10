---
layout: quote
---

# Exercise: Calculate Total from Prices

Adds up all prices in a list using a loop, then calculates total.


---
layout: quote
zoom: 1.2
---

# Instructions


You have a list of prices from a shopping trip. 
<br>
Write a program that loops through each price and adds it to a running total, 
<br>
then prints the final amount.

```python
prices = [12.99, 8.50, 24.00, 5.75, 15.25]
```


<v-click>

Expected output

```text
Total: $66.49
```

</v-click>

---
layout: quote
zoom: 1.3
---

# Starting code

```python
# Step 1: Create list of prices
prices = [12.99, 8.50, 24.00, 5.75, 15.25]

# Step 2: Initialize total to 0
total = 0

# Step 3: Loop through each price, add it to total

# Step 4: Print total
```


---
layout: quote
zoom: 1.3
---

# Solution

```python
prices = [12.99, 8.50, 24.00, 5.75, 15.25]

total = 0
for price in prices:
    total = total + price

print(f"Total: ${total:.2f}")
```