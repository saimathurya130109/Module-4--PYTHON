## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
<img width="698" height="482" alt="image" src="https://github.com/user-attachments/assets/083d0fc5-ed82-475c-b81b-d2e7e3ef9b52" />


## Output
<img width="617" height="176" alt="image" src="https://github.com/user-attachments/assets/891b0f85-b662-48d3-a12e-3c73f6677af3" />

## Result
The program defines dict1 and dict2, merges them inside merge() using the ** unpacking operator so shared key 'b' takes dict2's value (20), and prints the combined dictionary {'a': 1, 'b': 20, 'c': 3, 'd': 4}.
