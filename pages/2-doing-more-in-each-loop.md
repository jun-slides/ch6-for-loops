---
layout: quote
zoom: 0.9
---

# Doing more in each loop

You can do anything inside a loop — calculations, conditions, building new lists:

<v-click>

```python {*|6-8|10}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
item_number = 1

for product in products:
    print(f"{item_number}. {product}")
    item_number += 1

print(f"\nTotal products: {len(products)}")
```

</v-click>

<v-click>

 Output

</v-click>

<v-click>

```text
=== Product Catalog ===
1. Laptop
2. Mouse
3. Keyboard
4. Monitor
5. Headset

Total products: 5
```

</v-click>

