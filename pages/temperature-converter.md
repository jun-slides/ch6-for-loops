---
layout: quote
---

# Exercise: Temperature Converter

Converts a list of Celsius temperatures to Fahrenheit using a list comprehension.


**Starting code**

```python
celsius_temps = [0, 10, 20, 30, 37, 100]

# Formula: fahrenheit = (celsius * 9/5) + 32
# Expected: [32.0, 50.0, 68.0, 86.0, 98.6, 212.0]

fahrenheit_temps = []  # Replace with a comprehension
```

<v-click>

**Solution**

```python
celsius_temps = [0, 10, 20, 30, 37, 100]
fahrenheit_temps = [(c * 9/5) + 32 for c in celsius_temps]
print(fahrenheit_temps)
```

</v-click>
