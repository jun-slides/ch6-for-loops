---
layout: quote
---

# Exercise: Password Strength Checker (with loops!)

Loops through each character of a password to check if it has uppercase, lowercase, and digits.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/cdd4a4f269a3?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.9
---

# Instructions

<v-clicks>

1. Ask the user to create a password
2. Set up four boolean flags: `has_upper`, `has_lower`, `has_digit`, and `length_passed`
3. Loop through each character in the password — if it's uppercase, lowercase, or a digit, set the matching flag to `True`
4. After the loop, check separately if the password length meets the minimum (8 characters)
5. If all four conditions are met, print that the password passed — otherwise print that it's not suitable
6. Print a requirements checklist showing ✅ or ❌ for each condition

</v-clicks>


---
layout: quote
---

# Starting code

```python
password = input("Create a password: ")

has_upper = False
has_lower = False
has_digit = False
min_length = 8
length_passed = False

# Loop through each character in password
# Check if it's uppercase, lowercase, or a digit
# Set the matching variable to True

# Check all three and print the findings
```


---
layout: quote
zoom: 0.62
---

# Solution 1

````md magic-move {lines:true}
```python {*}
print("=====Password Strength Checker=====")
```

```python {3-7}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False
```

```python {9-14}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()
```

```python {16}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")
```

```python {18-24}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True
```

```python {26-27}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True
```

```python {29-32}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")
```

```python {34-35}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")

print()
print("Requirements checklist")
```

```python {37-40}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")

print()
print("Requirements checklist")

if length_passed:
    print(f"1. ✅ Minimum length {min_length}")
else:
    print(f"1. ❌ Minimum length {min_length}")
```

```python {42-45}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")

print()
print("Requirements checklist")

if length_passed:
    print(f"1. ✅ Minimum length {min_length}")
else:
    print(f"1. ❌ Minimum length {min_length}")

if has_upper:
    print("2. ✅ At least one upper case letter.")
else:
    print("2. ❌ At least one upper case letter.")
```

```python {47-50}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")

print()
print("Requirements checklist")

if length_passed:
    print(f"1. ✅ Minimum length {min_length}")
else:
    print(f"1. ❌ Minimum length {min_length}")

if has_upper:
    print("2. ✅ At least one upper case letter.")
else:
    print("2. ❌ At least one upper case letter.")

if has_lower:
    print("3. ✅ At least one lower case letter.")
else:
    print("3. ❌ At least one lower case letter.")
```

```python {52-55}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")

print()
print("Requirements checklist")

if length_passed:
    print(f"1. ✅ Minimum length {min_length}")
else:
    print(f"1. ❌ Minimum length {min_length}")

if has_upper:
    print("2. ✅ At least one upper case letter.")
else:
    print("2. ❌ At least one upper case letter.")

if has_lower:
    print("3. ✅ At least one lower case letter.")
else:
    print("3. ❌ At least one lower case letter.")

if has_digit:
    print("4. ✅ At least one digit.")
else:
    print("4. ❌ At least one digit.")
```

```python {*}
print("=====Password Strength Checker=====")

min_length = 8
has_upper = False
has_lower = False
has_digit = False
length_passed = False

print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

for char in password:
    if char.isupper():
        has_upper = True
    if char.islower():
        has_lower = True
    if char.isdigit():
        has_digit = True

if len(password) >= min_length:
    length_passed = True

if has_upper and has_lower and has_digit and length_passed:
    print("All Checks passed")
else:
    print("Password is not suitable.")

print()
print("Requirements checklist")

if length_passed:
    print(f"1. ✅ Minimum length {min_length}")
else:
    print(f"1. ❌ Minimum length {min_length}")

if has_upper:
    print("2. ✅ At least one upper case letter.")
else:
    print("2. ❌ At least one upper case letter.")

if has_lower:
    print("3. ✅ At least one lower case letter.")
else:
    print("3. ❌ At least one lower case letter.")

if has_digit:
    print("4. ✅ At least one digit.")
else:
    print("4. ❌ At least one digit.")
```
````


---
layout: quote
zoom: 0.62
---

# Solution 2

````md magic-move {lines:true}
```python {*}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False
```

```python {7-13}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()
```

```python {15}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")
```

```python {17-21}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break
```

```python {23-27}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break
```

```python {29-33}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break
```

```python {35-36}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length
```

```python {38-42}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")
```

```python {44-45}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")

print()
print('Requirements checklist')
```

```python {47-53}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")

print()
print('Requirements checklist')

# a list of lists. each item stores the message and the boolean that determines if the requirement was passed or not
reqs = [
    [f'Minimum length: {min_length}', length_check],
    ['At least one upper case letter', has_upper],
    ['At least one lower case letter', has_lower],
    ['At least one digit', has_digit],
]
```

```python {55-56}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")

print()
print('Requirements checklist')

# a list of lists. each item stores the message and the boolean that determines if the requirement was passed or not
reqs = [
    [f'Minimum length: {min_length}', length_check],
    ['At least one upper case letter', has_upper],
    ['At least one lower case letter', has_lower],
    ['At least one digit', has_digit],
]

# sorting the requirements list to display the passed requirements at the top.
reqs.sort(key=lambda x: x[1], reverse=True)
```

```python {58-66}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")

print()
print('Requirements checklist')

# a list of lists. each item stores the message and the boolean that determines if the requirement was passed or not
reqs = [
    [f'Minimum length: {min_length}', length_check],
    ['At least one upper case letter', has_upper],
    ['At least one lower case letter', has_lower],
    ['At least one digit', has_digit],
]

# sorting the requirements list to display the passed requirements at the top.
reqs.sort(key=lambda x: x[1], reverse=True)

# finally displaying the feedback using for loops this time.
req_num = 1
for req in reqs:
    msg = req[0]
    result = req[1]
    if result:
        print(f"{req_num}. ✅ {msg}")
    else:
        print(f"{req_num}. ❌ {msg}")
```

```python {68}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")

print()
print('Requirements checklist')

# a list of lists. each item stores the message and the boolean that determines if the requirement was passed or not
reqs = [
    [f'Minimum length: {min_length}', length_check],
    ['At least one upper case letter', has_upper],
    ['At least one lower case letter', has_lower],
    ['At least one digit', has_digit],
]

# sorting the requirements list to display the passed requirements at the top.
reqs.sort(key=lambda x: x[1], reverse=True)

# finally displaying the feedback using for loops this time.
req_num = 1
for req in reqs:
    msg = req[0]
    result = req[1]
    if result:
        print(f"{req_num}. ✅ {msg}")
    else:
        print(f"{req_num}. ❌ {msg}")

    req_num += 1
```

```python {*}
min_length = 8
has_lower = False
has_upper = False
has_digit = False
length_check = False

print("=====Password Strength Checker=====")
print("Criteria: ")
print(f"Requires a minimum length of {min_length} letters")
print("At least one lower case letter")
print("At least one upper case letter")
print("At least one digit")
print()

password = input("Enter a password: ")

# checking for a lowercase letter
for char in 'abcdefghijkmnopqrstuvwxyz':
    if char in password:
        has_lower = True
        break

# checking for a lowercase letter
for char in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ':
    if char in password:
        has_upper = True
        break

# checking for a digit
for char in '0123456789':
    if char in password:
        has_digit = True
        break

# checking for min length requirement
length_check = len(password) >= min_length

# finally giving the feedback
if length_check and has_upper and has_lower and has_digit:
    print("All requirements passed.")
else:
    print("Password not suitable")

print()
print('Requirements checklist')

# a list of lists. each item stores the message and the boolean that determines if the requirement was passed or not
reqs = [
    [f'Minimum length: {min_length}', length_check],
    ['At least one upper case letter', has_upper],
    ['At least one lower case letter', has_lower],
    ['At least one digit', has_digit],
]

# sorting the requirements list to display the passed requirements at the top.
reqs.sort(key=lambda x: x[1], reverse=True)

# finally displaying the feedback using for loops this time.
req_num = 1
for req in reqs:
    msg = req[0]
    result = req[1]
    if result:
        print(f"{req_num}. ✅ {msg}")
    else:
        print(f"{req_num}. ❌ {msg}")

    req_num += 1
```
````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Test with "hello", "Hello123", and "PASSWORD".

</v-click>

<v-click>

[MODIFY] Can you add logic to increase required uppercase letters to 3 instead of just 1?

</v-click>

<v-click>

Some fun password games to try: [password monster](https://www.passwordmonster.com/), [neil-fun](https://neal.fun/password-game/)

</v-click>
