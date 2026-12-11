---
layout: quote
---

# Project: Random password generator

Generates a random password after asking for number of letters, symbols and digits.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/083f55bdf219?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions:

The program will ask:

```text
How many letters would you like in your password?
How many symbols would you like?
How many numbers would you like?
```

<v-click>

The objective is to take the inputs from the user and then generate a random password.

</v-click>


---
layout: quote
---

# Password order

Generate the password in sequence. Letters, then symbols, then numbers. If the user wants 4 letters, 2 symbols and 3 numbers then the password might look like this:

```text
fgdx$*924
```

<v-click>

You can see that all the letters are together. All the symbols are together and all the numbers follow each other as well.

</v-click>

<v-click>

**Hint:** Remember you can use the `random.choice()` function to get a random item from a list. But you need to import the random module first.

</v-click>


---
layout: quote
zoom: 1.2
---

# Starting code

```python
letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]

symbols = ['!', '#', '$', '%', '&', '(', ')', '*', '+']

numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Write your code here
```


---
layout: quote
zoom: 0.9
---

# Solution

````md magic-move {lines:true}
```python {*}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))
```

```python {10}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

password = ""
```

```python {12-13}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

password = ""

for i in range(nr_letters):
    password += random.choice(letters)
```

```python {15-16}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

password = ""

for i in range(nr_letters):
    password += random.choice(letters)

for i in range(nr_symbols):
    password += random.choice(symbols)
```

```python {18-19}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

password = ""

for i in range(nr_letters):
    password += random.choice(letters)

for i in range(nr_symbols):
    password += random.choice(symbols)

for i in range(nr_numbers):
    password += random.choice(numbers)
```

```python {21|*}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

password = ""

for i in range(nr_letters):
    password += random.choice(letters)

for i in range(nr_symbols):
    password += random.choice(symbols)

for i in range(nr_numbers):
    password += random.choice(numbers)

print(f"Your password is: {password}")
```

````

<v-click>

[QUESTION] Notice that we are repeating the same loop 3 times, do you see an opportunity to use *nested loops* to avoid code duplication?

</v-click>





---
layout: quote
---

# Version 2: shuffled

Now the characters are shuffled.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/6615e9c21a2e?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions: Shuffled Version

In the advanced version of this project the final password does not follow a pattern. So the example above might look like this:

```text
x$d24g*f9
```

<v-click>

And every time you generate a password, the positions of the symbols, numbers, and letters are different. This will make the password more difficult for hackers to crack.

</v-click>


---
layout: quote
---

# Shuffling a list: method 1

One way is to create an empty list and loop through your list of characters and pop out the characters at random indexes till the list becomes empty.

````md magic-move {lines:true}
```python
import random

password = ['a', 'b', 'c', '1', '2', '3']
shuffled_password = []
```

```python
import random

password = ['a', 'b', 'c', '1', '2', '3']
shuffled_password = []

password_length = len(password)
```


```python
import random

password = ['a', 'b', 'c', '1', '2', '3']
shuffled_password = []

password_length = len(password)

for i in range(password_length):
    current_length = len(password)
    random_index = random.randint(0, current_length - 1)
```

```python
import random

password = ['a', 'b', 'c', '1', '2', '3']
shuffled_password = []

password_length = len(password)

for i in range(password_length):
    current_length = len(password)
    random_index = random.randint(0, current_length - 1)
    item = password.pop(random_index)
    shuffled_password.append(item)
```

```python
import random

password = ['a', 'b', 'c', '1', '2', '3']
shuffled_password = []

password_length = len(password)

for i in range(password_length):
    current_length = len(password)
    random_index = random.randint(0, current_length - 1)
    item = password.pop(random_index)
    shuffled_password.append(item)

print(password)            # Output: []
print(shuffled_password)   # Output: ['1', 'c', 'b', '2', 'a', '3']
```

````


---
layout: quote
---

# Shuffling a list: method 2

random module contains a function called `shuffle()` that shuffles the list in-place

````md magic-move {lines:true}
```python
import random

password = ['a', 'b', 'c', '1', '2', '3']
```


```python
import random

password = ['a', 'b', 'c', '1', '2', '3']

random.shuffle(password)   
print(password)    # Output: ['a', '3', 'b', '2', 'c', '1']
```
````