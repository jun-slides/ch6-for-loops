---
layout: quote
---

# Doing more in each loop

You can do anything inside a loop — calculations, conditions, building new lists:

<v-click>

Let's say you have a list of products and need to list them in a nice format

```python
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]
```

</v-click>

<v-click>

Output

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

---
layout: quote
zoom: 1.2
---

# printing product catalogue

<v-click>

````md magic-move {lines:true}

```python
=== Product Catalog ===
1. Laptop
2. Mouse
3. Keyboard
4. Monitor
5. Headset

Total products: 5
```

```python
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
```

```python
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")

for item in products:
    print(item)
```

```python
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1

for item in products:
    print(f"{num}. {item}")
```

```python
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1

for item in products:
    print(f"{num}. {item}")
    num += 1
```

```python
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1

for item in products:
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

````

</v-click>

---
layout: quote
zoom: 1.2
---

# product catalogue animation

````md magic-move {lines:true, duration:500}
```python {*|1|3|4}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1


for item in products:
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4|4-9|4,7}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 1


for item in products:
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,6-7|4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 1

#              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Laptop')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 1

#              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Laptop')
    print("1. Laptop")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 1

#              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Laptop')
    print("1. Laptop")    # 1. Laptop
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8|4,9}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 1

#              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Laptop')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,9|6-7}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 2

#              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Laptop')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {6-7|4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 2

#                        ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Mouse')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 2

#                        ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Mouse')
    print("2. Mouse")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 2

#                        ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Mouse')
    print("2. Mouse")    # 2. Mouse
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8|4,9}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 2

#                        ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Mouse')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,9|6-7}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 3

#                        ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Mouse')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {6-7|4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 3

#                                   ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Keyboard')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 3

#                                   ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Keyboard')
    print("3. Keyboard")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 3

#                                   ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Keyboard')
    print("3. Keyboard")    # 3. Keyboard
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8|4,9}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 3

#                                   ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Keyboard')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,9|6-7}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 4

#                                   ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Keyboard')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {6-7|4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 4

#                                              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Monitor')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 4

#                                              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Monitor')
    print("4. Monitor")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 4

#                                              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Monitor')
    print("4. Monitor")    # 4. Monitor
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8|4,9}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 4

#                                              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Monitor')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,9|6-7}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 5

#                                              ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Monitor')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {6-7|4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 5

#                                                         ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Headset')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 5

#                                                         ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Headset')
    print("5. Headset")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 5

#                                                         ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Headset')
    print("5. Headset")    # 5. Headset
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,8|4,9}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 5

#                                                         ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Headset')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {4,9|6-7}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 6

#                                                         ⬇️
for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:     # (item = 'Headset')
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {6-7|11}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 6


for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:  # no items left, loop ends
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```

```python {11}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 6


for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:  # no items left, loop ends
    print(f"{num}. {item}")
    num += 1

print("\nTotal products: 5")
```

```python {11}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1     # num: 6


for item in ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]:  # no items left, loop ends
    print(f"{num}. {item}")
    num += 1

print("\nTotal products: 5")    # Total products: 5
```

```python {*}
products = ["Laptop", "Mouse", "Keyboard", "Monitor", "Headset"]

print("=== Product Catalog ===")
num = 1


for item in products:
    print(f"{num}. {item}")
    num += 1

print(f"\nTotal products: {len(products)}")
```
````