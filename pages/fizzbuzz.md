---
layout: quote
---

# Exercise: Fizzbuzz

Write a program that prints the solution to the FizzBuzz exercise.


---
layout: quote
zoom: 1.3
---

# Instructions

These are the rules of the FizzBuzz exercise:

<v-clicks>

- Print each number from 1 to 100 in turn and include number 100.
- When the number is divisible by 3 then instead of printing the number it should print "Fizz".
- When the number is divisible by 5, then instead of printing the number it should print "Buzz".
- And if the number is divisible by both 3 and then instead of the number it should print "FizzBuzz"

</v-clicks>


---
layout: quote
zoom: 1.3
---

# It might start off like this

```text
1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
```


---
layout: quote
zoom: 1.3
---

# Starting code

```python
# Loop through numbers from 1 to 100 (including 100)
# if number is divisible by 3 then print "Fizz".
# if number is divisible by 5,  print "Buzz".
# if number is divisible by both 3 and 5 then print "FizzBuzz"
# if the number doesn't pass any of the conditions above then just print the number.
```


---
layout: quote
zoom: 1.3
---

# Solution

```python
target = 100
for number in range(1, target + 1):
    if number % 3 == 0 and number % 5 == 0:
        print("FizzBuzz")
    elif number % 3 == 0:
        print("Fizz")
    elif number % 5 == 0:
        print("Buzz")
    else:
        print(number)
```


---
layout: quote
zoom: 1.3
---

# How the FizzBuzz check works

Say the number is 15:

````md magic-move {lines:true}
```python {*|2}
number = 15
if number % 3 == 0 and number % 5 == 0:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {2}
number = 15
if 15 % 3 == 0 and 15 % 5 == 0:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {2}
number = 15
if 0 == 0 and 15 % 5 == 0:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {2}
number = 15
if 0 == 0 and 0 == 0:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {2}
number = 15
if True and True:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {2|3}
number = 15
if True:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {3}
number = 15
if True:
    print("FizzBuzz")   # FizzBuzz
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

```python {*}
number = 15
if number % 3 == 0 and number % 5 == 0:
    print("FizzBuzz")
elif number % 3 == 0:
    print("Fizz")
elif number % 5 == 0:
    print("Buzz")
else:
    print(number)
```

````
