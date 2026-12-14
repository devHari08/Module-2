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
```
num=int(input('Enter a number: '))
temp=num
c=0
while temp>0:
    c=(10*c)+temp%10
    temp=temp//10

if c==num:
    print('The number is pallindrome')
else:
    print('The number isnt a pallindrome')
```
## Output
<img width="302" height="152" alt="image" src="https://github.com/user-attachments/assets/7db5e07e-32e4-47c3-b208-dd6d3f7b90b7" />

## Result
Successfully wrote a Python program that checks whether a given number is a **palindrome** using loops.
