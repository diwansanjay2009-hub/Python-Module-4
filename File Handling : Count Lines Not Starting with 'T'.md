### 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do not start with the alphabet `'T'`.

### 🧠 Algorithm
1. **Open the file:** Open `story.txt` in read mode (`'r'`).
2. **Initialize a counter:** Set `count` to zero (`0`).
3. **Iterate through each line of the file:**
   * Check if the first character of the line is not `'T'`.
   * If the line does not start with `'T'`, increment `count` by `1`.
4. **Display the result:** After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

### 🧾 Program
```python
# Open the file story.txt in read mode
with open("story.txt", "r") as file:
    count = 0
    # Iterate through each line of the file
    for line in file:
        # Check if the first character is not 'T'
        if line and line[0] != 'T':
            count += 1

# Print the final count
print("Number of lines not starting with 'T':", count)
```

### 💻 Output
*(Assuming `story.txt` contains 5 lines, with 2 starting with `'T'` and 3 starting with other letters)*
```text
Number of lines not starting with 'T': 3
```

### ✅ Result
Thus, the Python program to count the number of lines in `story.txt` that do not start with the alphabet `'T'` was written and executed successfully.
