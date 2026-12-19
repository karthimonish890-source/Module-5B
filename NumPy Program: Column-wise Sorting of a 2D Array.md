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

arr = np.array([[3, 2, 1],
                [6, 5, 4],
                [9, 8, 7]])

result = np.sort(arr, axis=0)

print(result)


```

## Output
<img width="120" height="162" alt="Screenshot 2026-12-19 101221" src="https://github.com/user-attachments/assets/c59495f8-b6da-41e3-9616-124bf140fe8c" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
