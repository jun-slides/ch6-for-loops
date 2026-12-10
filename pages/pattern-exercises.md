---
layout: quote
---

# Pattern Exercises


<div class="grid grid-cols-2 gap-4 mt-4">

<div>

**Pattern 1: Growing Triangle**

```text
* 
* * 
* * * 
* * * * 
* * * * * 
```

</div>

<div>

**Pattern 2: Shrinking Triangle**

```text
* * * * * 
* * * * 
* * * 
* * 
* 
```

</div>

<div>

**Pattern 3: Square of Stars**

```text
* * * * * 
* * * * * 
* * * * * 
* * * * * 
* * * * * 
```

</div>

<div>

**Pattern 4: Number Staircase**

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```

</div>

</div>

---
layout: quote
---

# Pattern 1: Growing Triangle

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/0a8009a6f258?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---


# Solution

```python
rows = 5

for i in range(1, rows + 1):
    print("* " * i)
```



---
layout: quote
---

# Pattern 2: Shrinking Triangle

```text
* * * * * 
* * * * 
* * * 
* * 
* 
```


<v-click>

**Solution**

```python
rows = 5

for i in range(rows, 0, -1):
    print("* " * i)
```

</v-click>


---
layout: quote
---

# Pattern 3: Square of Stars

```text
* * * * * 
* * * * * 
* * * * * 
* * * * * 
* * * * * 
```

<v-click>

**Solution**

```python
size = 5

for i in range(size):
    print("* " * size)
```

</v-click>

<v-click>

[MODIFY] Try making a hollow square — stars only on the border, spaces inside.

</v-click>


---
layout: quote
---

# Pattern 4: Number Staircase

```text
1
1 2
1 2 3
1 2 3 4
1 2 3 4 5
```



<v-click>

**Solution**

````md magic-move {lines:true}
```python
rows = 5

for i in range(1, rows + 1):
    for j in range(1, i + 1):
        print(j, end=' ')

    print()

```

```python
rows = 5

for i in range(1, rows + 1):
    for j in range(1, i + 1):
        print(j, end=' ')

    print()

# Or a bit advanced, uses something called ' list comprehension'
for i in range(1, rows + 1):
    print(" ".join([str(n) for n in range(1, i + 1)]))
```
````

</v-click>
