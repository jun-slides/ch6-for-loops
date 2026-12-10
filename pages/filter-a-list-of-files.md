---
layout: quote
---

# Exercise: Filter a List of files

Filters a list of files to find only the images.

```python
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]
```


<v-click>

**Output**

```python
["photo.png", "logo.svg", "selfie.jpg", "banner.png"]
```


</v-click>

---
layout: quote
---

# Instructions

You have a list of files in a folder. Write a program that:

<v-clicks>

1. Loops through all the files
2. Checks if each file ends with an image extension (png, jpg, svg)
3. If it's an image, adds it to a new `images` list
4. Prints the images found and the count

</v-clicks>

<v-click>

**Hint:** Use slicing to get the last 3 characters of a filename: `file[-3:]`

</v-click>


---
layout: quote
zoom: 1.2
---

# Starting code

```python
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]

images = []

# Loop through each file
# If the last 3 characters are in ["png", "jpg", "svg"], it's an image
# Append it to the images list

# Print all files, then just the images and count
```


---
layout: quote
zoom: 1.2
---

# Solution

````md magic-move {lines:true}
```python {*}
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]
```

```python {6}
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]

images = []
```

```python {8-11}
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]

images = []

for file in files:
    last_chars = file[-3:]
    if last_chars in ["png", "jpg", "svg"]:
        images.append(file)
```

```python {13-15}
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]

images = []

for file in files:
    last_chars = file[-3:]
    if last_chars in ["png", "jpg", "svg"]:
        images.append(file)

print(f"All files: {files}")
print(f"Images only: {images}")
print(f"Found {len(images)} images")
```

```python {*}
files = [
    "photo.png", "notes.txt", "logo.svg", "report.pdf",
    "selfie.jpg", "data.csv", "banner.png", "readme.md"
]

images = []

for file in files:
    last_chars = file[-3:]
    if last_chars in ["png", "jpg", "svg"]:
        images.append(file)

print(f"All files: {files}")
print(f"Images only: {images}")
print(f"Found {len(images)} images")
```
````