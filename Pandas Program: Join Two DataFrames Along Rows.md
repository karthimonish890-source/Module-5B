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

df1 = pd.DataFrame({'Name': ['Arun', 'Bala'],
                    'Age': [20, 21]})

df2 = pd.DataFrame({'Name': ['Kumar', 'Ravi'],
                    'Age': [22, 23]})

new_df = pd.concat([df1, df2], axis=0)

print(new_df)
```

## Output
<img width="206" height="218" alt="Screenshot 2026-12-19 102136" src="https://github.com/user-attachments/assets/7ac603ef-57b4-4694-9b4b-658e8de4956a" />


## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
