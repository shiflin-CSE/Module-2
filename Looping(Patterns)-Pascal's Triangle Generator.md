# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
Add Code Here
'''
from math import factorial

n = int(input("Enter number of rows: "))

for i in range(n):
    print(" " * (n - i - 1), end="")
    for k in range(i + 1):
        c = factorial(i) // (factorial(k) * factorial(i - k))
        print(c, end=" ")
    print()
'''
## Sample Output
<img width="287" height="200" alt="image" src="https://github.com/user-attachments/assets/a76e4067-5819-459f-ac98-e7d924696fc4" />

## Result

Thus, the Python program to print Pascal's Triangle using the combination formula was executed successfully.
