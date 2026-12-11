### 🎯 Aim
To write a Python program that sorts a dictionary's:
* Keys in alphabetical order
* Values in alphabetical order

### 🧠 Algorithm
1. **Start the program.**
2. **Define a dictionary** with key-value pairs.
3. **Sort by Keys:**
   * Use `sorted(dictionary.items())`
   * Convert the result to a dictionary using `dict()`
4. **Sort by Values:**
   * Use `sorted(dictionary.items(), key=lambda item: item[1])`
   * Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

### 🧪 Program
```python
# Define a dictionary with key-value pairs
my_dict = {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'maroon'}

# Sort by Keys in alphabetical order
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort by Values in alphabetical order
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the original and sorted dictionaries
print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```

### 💻 Sample Output
```text
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'cherry': 'maroon'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'maroon', 'grape': 'purple'}
Sorted by Values: {'cherry': 'maroon', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```

### ✅ Result
Thus, the Python program to sort a dictionary's keys and values in alphabetical order was written and executed successfully.
