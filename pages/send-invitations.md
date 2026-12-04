---
layout: quote
---

# Exercise: Send Invitations

Generates a personalized party invitation for each guest in the list.


---
layout: quote
---

# Instructions

<v-clicks>

- Loop through a list of guests and print a personalized multi-line invitation for each one. Add a blank line between each invitation.

</v-clicks>


Expected output

```text
=== Party Invitations ===
Dear Alice,
You're invited to my party!
Saturday at 7pm
- Your friend

Dear Bob,
You're invited to my party!
Saturday at 7pm
- Your friend
```

<v-click>

...and so on for each guest.

</v-click>


---
layout: quote
---

# Starting code

```python
# Step 1: Create list of guests
guests = ["Alice", "Bob", "Charlie", "Diana", "Eve"]

print("=== Party Invitations ===")

# Step 2: Loop through each guest
# Print personalized invitation with their name
# Add blank line after each invitation
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
guests = ["Alice", "Bob", "Charlie", "Diana", "Eve"]
```

```python {3}
guests = ["Alice", "Bob", "Charlie", "Diana", "Eve"]

print("=== Party Invitations ===")
```

```python {5-10}
guests = ["Alice", "Bob", "Charlie", "Diana", "Eve"]

print("=== Party Invitations ===")

for guest in guests:
    print(f"Dear {guest},")
    print("You're invited to my party!")
    print("Saturday at 7pm")
    print("- Your friend")
    print()  # Blank line between invitations
```

```python {*}
guests = ["Alice", "Bob", "Charlie", "Diana", "Eve"]

print("=== Party Invitations ===")

for guest in guests:
    print(f"Dear {guest},")
    print("You're invited to my party!")
    print("Saturday at 7pm")
    print("- Your friend")
    print()  # Blank line between invitations
```
````


