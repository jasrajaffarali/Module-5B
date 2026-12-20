# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```
import numpy as np

# Get input from user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter elements row-wise:")
arr = np.array([[int(input(f"Element [{i}][{j}]: ")) for j in range(cols)] for i in range(rows)])

# Sort column-wise
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal Array:")
print(arr)
print("\nColumn-wise Sorted Array:")
print(sorted_arr)
```

## Output
<img width="1919" height="1022" alt="{13E7AE68-371A-4AD2-A4B0-1EB42529D4EA}" src="https://github.com/user-attachments/assets/aceb2149-08d8-4bb1-9512-cbcc1feb4444" />


## Result
 The NumPy program to sort a 2D array column-wise using np.sort(arr, axis=0) was executed successfully and the output was verified.
