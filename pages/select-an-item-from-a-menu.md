---
layout: quote
---

# Exercise: Select an item from a menu

Displays a numbered ATM menu using a loop, then lets the user pick an option by number.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/c9e7ded3a372?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.2
---

# Instructions: 

Part A, display the menu

<v-clicks>

1. Create a list of ATM options
2. Use a loop to print each option numbered from 1

</v-clicks>

<v-click>

Part B, handle the selection

</v-click>

<v-clicks>

1. Ask the user to enter a number
2. Validate: if the number is out of range, print an error message
3. Otherwise, print the selected option

</v-clicks>


---
layout: quote
zoom: 1.3
---

# Expected output

```text
=== ATM Menu ===
1. Check Balance
2. Deposit
3. Withdraw
4. Transfer
5. Exit

Enter your choice: 3
You selected: Withdraw
```


---
layout: quote
zoom: 1.3
---

# Starting code

```python
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]

print("=== ATM Menu ===")

# Part A: Loop through the menu and print each option numbered from 1

# Part B: Ask the user for their choice
# Validate — is the number in range?
# If valid, print the selected option
# If not, print an error message
```


---
layout: quote
zoom: 1.1
---

# Solution

````md magic-move {lines:true}
```python {*}
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]
```

```python {3}
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]

print("=== ATM Menu ===")
```

```python {5-9}
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]

print("=== ATM Menu ===")

# display the menu
item_number = 1
for option in menu:
    print(f"{item_number}. {option}")
    item_number += 1
```

```python {11-13}
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]

print("=== ATM Menu ===")

# display the menu
item_number = 1
for option in menu:
    print(f"{item_number}. {option}")
    item_number += 1

# get the choice input
print()
choice = int(input("Enter option #"))
```

```python {15-19}
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]

print("=== ATM Menu ===")

# display the menu
item_number = 1
for option in menu:
    print(f"{item_number}. {option}")
    item_number += 1

# get the choice input
print()
choice = int(input("Enter option #"))

# if correct input provided then choose the menu item from the list.
if 1 <= choice <= len(menu):
    print(f"You selected: {menu[choice - 1]}")
else:
    print(f"Invalid choice. Please enter a number between 1 and {len(menu)}.")
```

```python {*}
menu = ["Check Balance", "Deposit", "Withdraw", "Transfer", "Exit"]

print("=== ATM Menu ===")

# display the menu
item_number = 1
for option in menu:
    print(f"{item_number}. {option}")
    item_number += 1

# get the choice input
print()
choice = int(input("Enter option #"))

# if correct input provided then choose the menu item from the list.
if 1 <= choice <= len(menu):
    print(f"You selected: {menu[choice - 1]}")
else:
    print(f"Invalid choice. Please enter a number between 1 and {len(menu)}.")
```
````

