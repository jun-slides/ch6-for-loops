---
layout: quote
---

# Exercise: ATM Machine with for loops

This is the exact same exercise from the control flow part 2 chapter, but now with our knowledge of for loops we can make it a lot simpler and more concise.


---
layout: quote
zoom: 0.62
---

# Without for loops

Code from the if-else chapter. It doesn't use for loops:

````md magic-move {lines:true}
```python {*}
import sys
```

```python {3-8}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()
```

```python {10-19}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()
```

```python {21}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal
```

```python {23-26}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder
```

```python {28-31}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder
```

```python {33-36}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder
```

```python {38-41}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder
```

```python {43-46}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder
```

```python {48-51}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder
```

```python {53-54}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal
```

```python {56-58}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")
```

```python {60-61}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")
```

```python {63-64}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")
```

```python {66-67}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")
```

```python {69-70}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")

if ten_count > 0:
    print(f"{ten_count}x $10")
```

```python {72-73}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")

if ten_count > 0:
    print(f"{ten_count}x $10")

if five_count > 0:
    print(f"{five_count}x $5")
```

```python {75-76}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")

if ten_count > 0:
    print(f"{ten_count}x $10")

if five_count > 0:
    print(f"{five_count}x $5")

if one_count > 0:
    print(f"{one_count}x $1")
```

```python {78-80}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")

if ten_count > 0:
    print(f"{ten_count}x $10")

if five_count > 0:
    print(f"{five_count}x $5")

if one_count > 0:
    print(f"{one_count}x $1")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```

```python {*}
import sys

balance = 5000
print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

# 1000s
thousand_count = withdrawal // 1000
remainder = withdrawal % 1000
withdrawal = remainder

# 500s
five_hundred_count = withdrawal // 500
remainder = withdrawal % 500
withdrawal = remainder

# 100s
hundred_count = withdrawal // 100
remainder = withdrawal % 100
withdrawal = remainder

# 50s
fifty_count = withdrawal // 50
remainder = withdrawal % 50
withdrawal = remainder

# 10s
ten_count = withdrawal // 10
remainder = withdrawal % 10
withdrawal = remainder

# 5s
five_count = withdrawal // 5
remainder = withdrawal % 5
withdrawal = remainder

# 1s
one_count = withdrawal

print("Here's your cash")
if thousand_count > 0:
    print(f"{thousand_count}x $1000")

if five_hundred_count > 0:
    print(f"{five_hundred_count}x $500")

if hundred_count > 0:
    print(f"{hundred_count}x $100")

if fifty_count > 0:
    print(f"{fifty_count}x $50")

if ten_count > 0:
    print(f"{ten_count}x $10")

if five_count > 0:
    print(f"{five_count}x $5")

if one_count > 0:
    print(f"{one_count}x $1")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```
````


---
layout: quote
---

# Interactive demo

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/e1af726c277f?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 0.9
---

# Instructions

Simulate an ATM using a list of denominations and a `for` loop. The key insight: instead of writing one `if` per denomination, a single loop handles all of them.

<v-clicks>

1. Start with a balance of &#36;5000 and a list of denominations: `[1000, 500, 100, 50, 10, 5, 1]`
2. Ask the user how much to withdraw
3. Validate: reject if over balance, negative, or zero
4. Loop through denominations — for each, calculate how many notes fit (`//`) and the remainder (`%`)
5. Print the breakdown and remaining balance

</v-clicks>


---
layout: quote
---

# Expected output

```text
===== Python ATM Machine 💵 =====

Current balance: $5000
Please enter the withdrawal amount: $670

Here's your cash
1x $500
1x $100
1x $50
1x $20

Remaining balance: $4330
Thanks for using the ATM 🪙
```

<v-click>

**Example input:** &#36;670

</v-click>


---
layout: quote
zoom: 0.62
---

# Starting code

```python
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

# Step 1: Validate the withdrawal amount
# Reject if over balance, negative, or zero
if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    sys.exit()

# Step 2: Subtract withdrawal from balance

# Step 3: Loop through denominations
# For each denomination, calculate: count = withdrawal // value
# Then update: withdrawal = withdrawal % value
# If count > 0 Print the cash breakdown

print("Here's your cash")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```


---
layout: quote
zoom: 0.62
---

# Solution 1

````md magic-move {lines:true}
```python {*}
import sys
```

```python {3-4}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]
```

```python {6-10}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()
```

```python {12-20}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    sys.exit()
```

```python {22}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    sys.exit()

balance -= withdrawal
```

```python {24-29}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    sys.exit()

balance -= withdrawal

print("Here's your cash")
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")
```

```python {31-33}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    sys.exit()

balance -= withdrawal

print("Here's your cash")
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```

```python {*}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    sys.exit()

balance -= withdrawal

print("Here's your cash")
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```
````


---
layout: quote
zoom: 0.62
---

# Solution 2

````md magic-move {lines:true}
```python {*}
import sys
```

```python {3-4}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]
```

```python {6-10}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()
```

```python {12-21}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()
```

```python {23}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal
```

```python {25-30}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

result = []
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        result.append([count, value])
```

```python {32-36}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

result = []
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        result.append([count, value])

print("Here's your cash")
for item in result:
    count = item[0]
    value = item[1]
    print(f"{count}x ${value}")
```

```python {38-40}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

result = []
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        result.append([count, value])

print("Here's your cash")
for item in result:
    count = item[0]
    value = item[1]
    print(f"{count}x ${value}")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```

```python {*}
import sys

balance = 5000
denominations = [1000, 500, 100, 50, 10, 5, 1]

print("===== Python ATM Machine 💵 =====")
print()
print(f"Current balance: ${balance}")
withdrawal = int(input("Please enter the withdrawal amount: $"))
print()

if withdrawal > balance:
    print("Withdrawal amount too much, sorry")
    sys.exit()
elif withdrawal < 0:
    print("Negative withdrawal? Not allowed sorry")
    sys.exit()
elif withdrawal == 0:
    print("You didn't withdraw anything.")
    print("Thanks anyways for wasting electricity.")
    sys.exit()

balance -= withdrawal

result = []
for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        result.append([count, value])

print("Here's your cash")
for item in result:
    count = item[0]
    value = item[1]
    print(f"{count}x ${value}")

print()
print(f"Remaining balance: ${balance}")
print("Thanks for using the ATM 🪙 ")
```
````


---
layout: quote
---

# How the denominations loop works

Trace with withdrawal = 670 and three denominations:

````md magic-move {lines:true}
```python {*|4}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")
```

```python {4|5}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")
```

```python {5}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 670 // 500
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")
```

```python {5|6}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")
```

```python {6}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = 670 % 500
    if count:
        print(f"{count}x ${value}")
```

```python {6|7}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = 170
    if count:
        print(f"{count}x ${value}")
```

```python {7}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = 170
    if 1:
        print(f"{count}x ${value}")
```

```python {7|8}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = 170
    if True:
        print(f"{count}x ${value}")
```

```python {8}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = 170
    if True:
        print(f"1x $500")
```

```python {8|4}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 500
    count = 1
    withdrawal = 170
    if True:
        print(f"1x $500")   # 1x $500
```

```python {4|5}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 100
    count = 1
    withdrawal = 170
    if True:
        print(f"1x $500")   # 1x $500
```

```python {5}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 100
    count = 170 // 100
    withdrawal = 170
    if True:
        print(f"1x $500")   # 1x $500
```

```python {5|6}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 100
    count = 1
    withdrawal = 170
    if True:
        print(f"1x $500")   # 1x $500
```

```python {6}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 100
    count = 1
    withdrawal = 170 % 100
    if True:
        print(f"1x $500")   # 1x $500
```

```python {6|7|8}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 100
    count = 1
    withdrawal = 70
    if True:
        print(f"1x $500")   # 1x $500
```

```python {8}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:   # value = 100
    count = 1
    withdrawal = 70
    if True:
        print(f"1x $100")   # 1x $100
```

```python {*}
denominations = [500, 100, 50]
withdrawal = 670

for value in denominations:
    count = withdrawal // value
    withdrawal = withdrawal % value
    if count:
        print(f"{count}x ${value}")
```

````
