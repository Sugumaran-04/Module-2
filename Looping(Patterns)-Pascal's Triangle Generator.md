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
rows = int(input("Enter the number of rows: "))
row = [1]
for i in range(rows):
    print(" " * (rows - i - 1) + " ".join(map(str, row)))
    row = [1] + [row[j] + row[j + 1] for j in range(len(row) - 1)] + [1]
## Sample Output
<img width="430" height="257" alt="image" src="https://github.com/user-attachments/assets/3cb86501-605f-4b35-b8ea-556fb1fbe223" />

## Result

The program was sucessfully executed
