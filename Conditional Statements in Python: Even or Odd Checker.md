# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
```
# Get a number from the user
num = int(input("Enter a number: "))

# Check whether the number is even or odd
if num % 2 == 0:
    print(num, "is an Even number")
else:
    print(num, "is an Odd number")
```
## Output
```
Enter a number: 10
10 is an Even number
```
## Result
Thus, the Python program to check whether a given number is even or odd using if...else statements was executed successfully.
