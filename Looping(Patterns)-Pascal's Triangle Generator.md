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
```
import math
a=int(input('Enter no of rows: '))
for i in range(a):
    print(" " * (a-1-i),end='')

    for k in range(i+1):
        val=math.factorial(i)//(math.factorial(k)*math.factorial(i-k))
        print(val,end=' ')
    print()
```
## Sample Output
<img width="207" height="105" alt="image" src="https://github.com/user-attachments/assets/4e792e55-ef90-42c6-b120-fe3071bda9d4" />

## Result
Successfully wrote a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.
