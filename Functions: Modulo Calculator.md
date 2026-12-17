# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
def modulo(a, b):
    return a % b
x = int(input("Enter the first number: "))
y = int(input("Enter the second number: "))
if y != 0:
    print("Result:", modulo(x, y))
else:
    print("Cannot take modulo by zero.")
## Output
<img width="460" height="215" alt="image" src="https://github.com/user-attachments/assets/63ab25fb-c51d-4755-96a2-23bb0339c200" />

## Result
the result was sucessfully executed
