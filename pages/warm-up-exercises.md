---
layout: quote
---

# Warm up exercises

1. Pizzas: Part A, print each pizza name

Expected output

```text
pepperoni
margherita
bbq chicken
hawaiian
```

Code

````md magic-move {lines:true}
```python
# store all the pizzas in a list

# Loop through each pizza in the list
# Print the pizza name
```

```python
pizzas = ["pepperoni", "margherita", "bbq chicken", "hawaiian"]

# Loop through each pizza in the list
# Print the pizza name
```

```python
pizzas = ["pepperoni", "margherita", "bbq chicken", "hawaiian"]

for pizza in pizzas:
    print(pizza)
```


````


---
layout: quote
---

# Warm up exercises


1. Pizzas: Part B, print a sentence for each pizza

Expected output


```text
I like pepperoni pizza.
I like margherita pizza.
I like bbq chicken pizza.
I like hawaiian pizza.
```

Code

````md magic-move {lines:true}
```python
pizzas = ["pepperoni", "margherita", "bbq chicken", "hawaiian"]

# Loop through each pizza
# Print: "I like [pizza] pizza."
```

```python
pizzas = ["pepperoni", "margherita", "bbq chicken", "hawaiian"]

for pizza in pizzas:
    print(f"I like {pizza} pizza.")
```
````



---
layout: quote
---

# Warm up exercises

1. Pizzas: Part C, add a message outside the loop

Output

```text
I like pepperoni pizza.
I like margherita pizza.
I like bbq chicken pizza.
I like hawaiian pizza.
I really love pizza!
```

Code

````md magic-move {lines:true}
```python
pizzas = ["pepperoni", "margherita", "bbq chicken", "hawaiian"]

# Loop through each pizza and print a sentence

# Outside the loop: print "I really love pizza!"
```

```python
pizzas = ["pepperoni", "margherita", "bbq chicken", "hawaiian"]

for pizza in pizzas:
    print(f"I like {pizza} pizza.")

print("I really love pizza!")
```

````


---
layout: quote
---

# Warm up exercises

2. Animals: Part A, print each animal name

Expected output

```text
dog
cat
rabbit
hamster

```

Code

````md magic-move {lines:true}
```python
# Store the animals in a list

# Loop through each animal
# Print the animal name
```

```python
pets = ["dog", "cat", "rabbit", "hamster"]

# Loop through each animal
# Print the animal name
```

```python
pets = ["dog", "cat", "rabbit", "hamster"]

for animal in pets:
    print(animal)
```

````

---
layout: quote
---


# Warm up exercises

2. Animals: Part B, print a sentence for each animal

Expected output

```text
A dog would make a great pet.
A cat would make a great pet.
A rabbit would make a great pet.
A hamster would make a great pet.
```

Code

````md magic-move {lines:true}
```python
pets = ["dog", "cat", "rabbit", "hamster"]

# Loop through each animal
# Print: "A [animal] would make a great pet."
```

```python
pets = ["dog", "cat", "rabbit", "hamster"]

for animal in pets:
    print(f"A {animal} would make a great pet.")
```

````

---
layout: quote
---

# Warm up exercises

2. Animals: Part C, add a summary outside the loop

Output

```text
A dog would make a great pet.
A cat would make a great pet.
A rabbit would make a great pet.
A hamster would make a great pet.
Any of these animals would make a great pet!
```

Code

````md magic-move {lines:true}
```python
pets = ["dog", "cat", "rabbit", "hamster"]

# Loop through each animal and print a sentence

# Outside the loop: print "Any of these animals would make a great pet!"
```

```python
pets = ["dog", "cat", "rabbit", "hamster"]

for animal in pets:
    print(f"A {animal} would make a great pet.")

print("Any of these animals would make a great pet!")
```

````

