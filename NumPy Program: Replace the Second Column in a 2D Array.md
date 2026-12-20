# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
```
import numpy as np

# Get input from user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter elements row-wise:")
arr = np.array([[int(input(f"Element [{i}][{j}]: ")) for j in range(cols)] for i in range(rows))

print("\nEnter new second column values:")
new_col = np.array([int(input(f"Element [{i}]: ")) for i in range(rows)])

print("\nOriginal Array:")
print(arr)

# Delete second column (index 1)
temp_arr = np.delete(arr, 1, axis=1)

# Insert new column at position 1
result_arr = np.insert(temp_arr, 1, new_col, axis=1)

print("\nArray after replacing second column:")
print(result_arr)
```

## Output
````<img width="1918" height="1027" alt="{15713CF4-B631-4DC9-A7C0-398F676FA580}" src="https://github.com/user-attachments/assets/e4e114aa-75bd-44ce-9e65-2bb11c3a89d4" />

## Result
The NumPy program to replace the second column in a 2D array using np.delete() and np.insert() was executed successfully and the output was verified.
