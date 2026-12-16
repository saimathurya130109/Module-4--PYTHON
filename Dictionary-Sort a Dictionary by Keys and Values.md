# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
<img width="883" height="595" alt="image" src="https://github.com/user-attachments/assets/8f6076ea-d3c0-4204-8426-1235ab1fd2d9" />


## Sample Output
<img width="922" height="273" alt="image" src="https://github.com/user-attachments/assets/eec75d34-1292-485b-9914-3354f3f22599" />

## Result
The program defines a dictionary of key-value pairs, sorts its items alphabetically by keys using sorted(dictionary.items()) and by values using sorted(dictionary.items(), key=lambda item: item[1]), converts both back to dictionaries with dict(), and displays all three dictionaries.
