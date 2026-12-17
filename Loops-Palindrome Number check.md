## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
num = int(input("Enter a number: "))
temp = num
reverse = 0
while temp > 0:
    digit = temp % 10
    reverse = reverse * 10 + digit
    temp = temp // 10
if num >= 0 and num == reverse:
    print(num, "is a palindrome")
else:
    print(num, "is not a palindrome")
## Output
<img width="405" height="268" alt="image" src="https://github.com/user-attachments/assets/0d9da630-4e27-4e36-9b2f-46155266e299" />
<img width="432" height="257" alt="image" src="https://github.com/user-attachments/assets/c3093122-5c6f-4352-8c19-34db4b0a57ea" />

## Result
The Program was sucessfully executed
