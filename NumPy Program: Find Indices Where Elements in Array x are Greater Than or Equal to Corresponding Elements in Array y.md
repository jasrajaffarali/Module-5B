# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```
import numpy as np

x = np.array([10, 20, 30, 40, 50])
y = np.array([15, 20, 25, 40, 60])

print("Array x:", x)
print("Array y:", y)

print("\nx > y:", x > y)
print("x == y:", x == y)

indices = np.where(x >= y)
print("\nIndices where x >= y:", indices)
print("Elements of x where x >= y:", x[indices])
```

## Output
<img width="1920" height="1021" alt="{566518C5-D79E-424C-B2DA-8AFBED560000}" src="https://github.com/user-attachments/assets/3b6834b2-541f-45d7-9772-107176ae57ac" />

## Result
The NumPy program to find indices where elements in array x are greater than or equal to corresponding elements in array y using np.where(x >= y) was executed successfully and the output was verified.
