---
layout: quote
---

# Project: Random password generator

Generates a random password after asking for number of letters, symbols and digits.

**Version 1**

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

# Instructions: Easy Version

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
zoom: 0.8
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
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
# Password Generator Project
import random
```

```python {4}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)
```

```python {6-9}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))
```

```python {11-12}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Easy Level
password = ""
```

```python {14-15}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Easy Level
password = ""

for i in range(nr_letters):
    password += random.choice(letters)
```

```python {17-18}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Easy Level
password = ""

for i in range(nr_letters):
    password += random.choice(letters)

for i in range(nr_symbols):
    password += random.choice(symbols)
```

```python {20-21}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Easy Level
password = ""

for i in range(nr_letters):
    password += random.choice(letters)

for i in range(nr_symbols):
    password += random.choice(symbols)

for i in range(nr_numbers):
    password += random.choice(numbers)
```

```python {23}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Easy Level
password = ""

for i in range(nr_letters):
    password += random.choice(letters)

for i in range(nr_symbols):
    password += random.choice(symbols)

for i in range(nr_numbers):
    password += random.choice(numbers)

print(f"Your password is: {password}")
```

```python {*}
# Password Generator Project
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Easy Level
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


---
layout: quote
---

# Your turn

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

# Instructions: Hard Version

When you've completed the easy version, you're ready to tackle the hard version. In the advanced version of this project the final password does not follow a pattern. So the example above might look like this:

```text
x$d24g*f9
```

<v-click>

And every time you generate a password, the positions of the symbols, numbers, and letters are different. This will make the password more difficult for hackers to crack.

</v-click>


---
layout: quote
zoom: 0.8
---

# Starting code

```python
letters = [
    'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm',
    'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
]

numbers = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']

symbols = ['!', '#', '$', '%', '&', '(', ')', '*', '+']

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Write your code here
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
import random
```

```python {3}
import random

# letters, symbols and numbers lists (same as the starting code)
```

```python {5-8}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))
```

```python {10-11}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []
```

```python {13-15}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)
```

```python {17-19}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)
```

```python {21-23}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)

for i in range(nr_numbers):
    char = random.choice(numbers)
    password_list.append(char)
```

```python {25}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)

for i in range(nr_numbers):
    char = random.choice(numbers)
    password_list.append(char)

random.shuffle(password_list)
```

```python {27-29}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)

for i in range(nr_numbers):
    char = random.choice(numbers)
    password_list.append(char)

random.shuffle(password_list)

password = ""
for char in password_list:
    password += char
```

```python {31-32}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)

for i in range(nr_numbers):
    char = random.choice(numbers)
    password_list.append(char)

random.shuffle(password_list)

password = ""
for char in password_list:
    password += char

# or we could do
# password = ''.join(password_list)
```

```python {34}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)

for i in range(nr_numbers):
    char = random.choice(numbers)
    password_list.append(char)

random.shuffle(password_list)

password = ""
for char in password_list:
    password += char

# or we could do
# password = ''.join(password_list)

print(f"Your password is: {password}")
```

```python {*}
import random

# letters, symbols and numbers lists (same as the starting code)

print("Welcome to the PyPassword Generator!")
nr_letters = int(input("How many letters would you like in your password?\n"))
nr_symbols = int(input(f"How many symbols would you like?\n"))
nr_numbers = int(input(f"How many numbers would you like?\n"))

# Hard Level
password_list = []

for i in range(nr_letters):
    char = random.choice(letters)
    password_list.append(char)

for i in range(nr_symbols):
    char = random.choice(symbols)
    password_list.append(char)

for i in range(nr_numbers):
    char = random.choice(numbers)
    password_list.append(char)

random.shuffle(password_list)

password = ""
for char in password_list:
    password += char

# or we could do
# password = ''.join(password_list)

print(f"Your password is: {password}")
```
````


---
layout: quote
---

# Your turn

<v-click>

[QUESTION] Instead of asking for number of characters, what if the program chose them randomly as well?

</v-click>
