---
layout: quote
---

# Exercise: Celsius to Fahrenheit

Converts a list of Celsius temperatures to Fahrenheit and prints each result.


---
layout: quote
---

# Instructions

You have a list of Celsius temperatures: `[0, 20, 37, 100]`.

Write a loop that:

<v-clicks>

1. Goes through each temperature in the list
2. Converts it to Fahrenheit using: `fahrenheit = celsius * 9/5 + 32`
3. Prints: `0°C = 32.0°F` (and so on for each temperature)

</v-clicks>

<v-click>

Expected output

```text
0°C = 32.0°F
20°C = 68.0°F
37°C = 98.6°F
100°C = 212.0°F
```
</v-click>

---
layout: quote
zoom: 1.3
---

# Starting code

```python
celsius_temps = [0, 20, 37, 100]

# Loop through each temperature
# Convert to Fahrenheit: celsius * 9/5 + 32
# Print: "0°C = 32.0°F"
```


---
layout: quote
zoom: 1.3
---

# Solution

```python
celsius_temps = [0, 20, 37, 100]

for celsius in celsius_temps:
    fahrenheit = celsius * 9/5 + 32
    print(f"{celsius}°C = {fahrenheit:.1f}°F")
```
