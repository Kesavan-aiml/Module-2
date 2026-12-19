# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim


To write a Python program to convert the number 16 into its binary representation using built-in Python functions.

## 🧠 Algorithm
~~~
Assign the value 16 to a variable a.
Use the built-in bin() function to convert the number to binary.
Print the result .
~~~
## 🧾 Program
~~~
a = 16
b = bin(a)
print("Binary representation:", b)
~~~

## Output

<img width="357" height="55" alt="image" src="https://github.com/user-attachments/assets/d542cacb-865e-48e9-9989-a656a9c4d84c" />

## Result
Thus, the Python program to convert the number 16 into its binary representation using the built-in bin() function was executed successfully and the output was verified.


# Functions in Python: Modulo Calculator


## 🎯 Aim


To write a Python program that defines a function which accepts two values and returns their modulo using the % operator.

## 🧠 Algorithm
~~~
Define a function called result that takes two arguments a and b.
Inside the function, compute the modulo using a % b.
Print the result of the modulo operation.
Get two integer inputs from the user.
Call the result function with the user-provided values.
~~~
## 🧾 Program
~~~
def result(a, b):
    print("Modulo:", a % b)

a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

result(a, b)
~~~

## Output

<img width="308" height="110" alt="image" src="https://github.com/user-attachments/assets/6866bdf5-68bd-4dd7-8ea9-b93c25afaaaa" />


## Result
Thus, the Python program to define a function that accepts two values and returns their modulo using the % operator was executed successfully and the output was verified.

# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
~~~
a = int(input("Enter first number: "))
b = int(input("Enter second number: "))

f = lambda a, b: a + b

print("Sum:", f(a, b))

~~~

## Output

<img width="397" height="108" alt="image" src="https://github.com/user-attachments/assets/50af9263-562e-4df8-a430-340ca605e7a9" />


## Result

Thus, the Python program to define a lambda function that takes two arguments and returns their sum was executed successfully and the output was verified.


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
~~~
from math import factorial

rows = int(input("Enter the number of rows: "))

for i in range(rows):
    for j in range(rows - i - 1):
        print(" ", end="")

    for j in range(i + 1):
        value = factorial(i) // (factorial(j) * factorial(i - j))
        print(value, end=" ")

    print()

~~~

## Sample Output

<img width="403" height="187" alt="image" src="https://github.com/user-attachments/assets/977528de-b4a5-4685-909b-f08cf822ed0c" />


## Result

Thus, the Python program to generate Pascal’s Triangle using numbers for the given number of rows was executed successfully and the output was verified.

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
~~~
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not Palindrome")

~~~
## Output

<img width="238" height="60" alt="image" src="https://github.com/user-attachments/assets/572aab80-7d7d-4c51-854d-11119566c72f" />


## Result

Thus, the Python program to check whether a given number is a palindrome using loops was executed successfully and the output was verified.


