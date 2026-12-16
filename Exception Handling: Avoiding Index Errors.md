# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
<img width="665" height="352" alt="image" src="https://github.com/user-attachments/assets/9926affa-12fc-4610-95bb-196983a1f75b" />

## Output
<img width="412" height="162" alt="image" src="https://github.com/user-attachments/assets/429c2c5f-2d5d-49f1-bed3-ce9759d20b72" />

## Result
The program defines list1 ([10, 20, 30, 40]), tries to access list1[5] inside a try block, catches the resulting IndexError in the except block, and prints "You're out of list range" instead of crashing.
