# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program

```
import pandas as pd

data = {
    'Name': ['Arun', 'Bala', 'Kumar'],
    'Age': [20, 21, 22],
    'City': ['Chennai', 'Madurai', 'Thanjavur']
}

df = pd.DataFrame(data, index=['a', 'b', 'c'])

print(df)
```

## Output
<img width="300" height="177" alt="Screenshot 2026-12-19 101900" src="https://github.com/user-attachments/assets/7f1eb98a-d18f-4583-98dd-cf5f4613bc49" />

## Result
Thus, the Python program was executed successfully, and the expected output was obtained.
