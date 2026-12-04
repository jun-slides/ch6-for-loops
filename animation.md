```python {*|1|4}
students = ["Alice", "Bob", "Charlie"]


for student in students:
    print(f"Hello {student}!")
```


```python
students = ["Alice", "Bob", "Charlie"]

#                 ⬇️
for student in ["Alice", "Bob", "Charlie"]:     # (student = 'Alice')
    print(f"Hello {student}!")
```



```python
students = ["Alice", "Bob", "Charlie"]

#                         ⬇️
for student in ["Alice", "Bob", "Charlie"]:
    print(f"Hello {student}!")
```


```python
students = ["Alice", "Bob", "Charlie"]

#                                  ⬇️
for student in ["Alice", "Bob", "Charlie"]:
    print(f"Hello {student}!")
```