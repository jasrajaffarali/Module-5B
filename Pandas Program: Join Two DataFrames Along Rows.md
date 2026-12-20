# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

```
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4', 'S5'],
    'name': ['Danniella Fenton', 'Ryder Storey', 'Bryce Jensen', 'Ed Bernal', 'Kwame Morin'],
    'marks': [200, 210, 190, 222, 199]
}

student_data2 = {
    'student_id': ['S6', 'S7', 'S8', 'S9', 'S10'],
    'name': ['Scarlette Fisher', 'Carla Williamson', 'Dante Morse', 'Kaiser William', 'Madeleine Bray'],
    'marks': [201, 200, 198, 219, 201]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

print("First DataFrame:")
print(df1)
print("\nSecond DataFrame:")
print(df2)

result = pd.concat([df1, df2], axis=0, ignore_index=True)

print("\nJoined DataFrame along rows:")
print(result)
```

## Output
<img width="1918" height="1018" alt="{FDBA8207-F658-4D8F-B63D-85CC5B655396}" src="https://github.com/user-attachments/assets/8b0d6c2f-895d-4343-9087-42f36dbc8642" />

## Result
The Pandas program to join two DataFrames along rows using pd.concat() was executed successfully and the output was verified.
