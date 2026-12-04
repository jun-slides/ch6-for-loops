---
layout: quote
---

# Exercise: Currency formatting

Converts numbers to strings and puts a currency symbol


---
layout: quote
---

# Instructions

You have a list of prices of type float.

For each price:

<v-clicks>

1. Format the price: <code>10</code> → <code>"&#36;10.00"</code>
2. Append the formatted price to <code>formatted_prices</code>

</v-clicks>


---
layout: quote
---

# Expected output

```text
prices: [12.99, 24.5, 8.0, 49.99, 3.75]
formatted prices: ['$12.99', '$24.50', '$8.00', '$49.99', '$3.75']
```


---
layout: quote
---

# Starting code

```python
prices = [12.99, 24.50, 8.00, 49.99, 3.75]
formatted_prices = []
symbol = '$'

for price in prices:
    # Step 1: convert the price to string and put a currency symbol
    # Step 2: Append to formatted_prices
    pass

print(f"prices: {prices}")
print(f"formatted prices: {formatted_prices}")
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
prices = [12.99, 24.50, 8.00, 49.99, 3.75]
formatted_prices = []
symbol = '$'
```

```python {5-7}
prices = [12.99, 24.50, 8.00, 49.99, 3.75]
formatted_prices = []
symbol = '$'

for price in prices:
    formatted_price = f"{symbol}{price:.2f}" # symbol + str(price) will also work
    formatted_prices.append(formatted_price)
```

```python {9-10}
prices = [12.99, 24.50, 8.00, 49.99, 3.75]
formatted_prices = []
symbol = '$'

for price in prices:
    formatted_price = f"{symbol}{price:.2f}" # symbol + str(price) will also work
    formatted_prices.append(formatted_price)

print(f"prices: {prices}")
print(f"formatted prices: {formatted_prices}")
```

```python {*}
prices = [12.99, 24.50, 8.00, 49.99, 3.75]
formatted_prices = []
symbol = '$'

for price in prices:
    formatted_price = f"{symbol}{price:.2f}" # symbol + str(price) will also work
    formatted_prices.append(formatted_price)

print(f"prices: {prices}")
print(f"formatted prices: {formatted_prices}")
```
````


---
layout: quote
---

# Your turn

<v-click>

[QUESTION] Can you solve it the opposite way? start with formatted prices and convert them to float ?

</v-click>
