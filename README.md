# Module-2 — Python Lab Record Programs

Complete Python programs, verified outputs, and results for **Module-2**.

## Exercises

1. [Built-in Functions-Binary Conversion](./Built-in%20Functions-Binary%20Conversion.md)
2. [Functions: Modulo Calculator](./Functions%3A%20Modulo%20Calculator.md)
3. [Lambda Function: Addition of Two Numbers](./Lambda%20Function%3A%20Addition%20of%20Two%20Numbers.md)
4. [Looping(Patterns)-Pascal's Triangle Generator](./Looping%28Patterns%29-Pascal%27s%20Triangle%20Generator.md)
5. [Loops-Palindrome Number check](./Loops-Palindrome%20Number%20check.md)

---

## 1. Built-in Functions-Binary Conversion

### Aim

To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

### Program

```python
a = 16
binary_val = bin(a)
print("Binary value of", a, "is:", binary_val)
```

### Output

```text
Binary value of 16 is: 0b10000
```

### Result

Thus, the Python program to convert the number 16 into its binary representation using the built-in bin() function was written, executed, and verified successfully.

---

## 2. Functions: Modulo Calculator

### Aim

To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

### Program

```python
def result(a, b):
    mod = a % b
    print("Modulo result:", mod)


x = int(input("Enter first number: "))
y = int(input("Enter second number: "))
result(x, y)
```

### Output

```text
Enter first number: 17
Enter second number: 5
Modulo result: 2
```

### Result

Thus, the Python program using a function to compute and display the modulo of two numbers was written, executed, and verified successfully.

---

## 3. Lambda Function: Addition of Two Numbers

### Aim

To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

### Program

```python
x = int(input("Enter first number: "))
y = int(input("Enter second number: "))
f = lambda a, b: a + b
print("Sum:", f(x, y))
```

### Output

```text
Enter first number: 12
Enter second number: 8
Sum: 20
```

### Result

Thus, the Python program to add two numbers using a lambda function was written, executed, and verified successfully.

---

## 4. Looping(Patterns)-Pascal's Triangle Generator

### Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

### Program

```python
import math

rows = int(input("Enter the number of rows: "))
for n in range(rows):
    print(" " * (rows - n - 1), end="")
    for k in range(n + 1):
        val = math.factorial(n) // (math.factorial(k) * math.factorial(n - k))
        print(val, end=" ")
    print()
```

### Output

```text
Enter the number of rows: 5
    1 
   1 1 
  1 2 1 
 1 3 3 1 
1 4 6 4 1
```

### Result

Thus, the Python program to generate Pascal's Triangle for a given number of rows was written, executed, and verified successfully.

---

## 5. Loops-Palindrome Number check

### Aim

To write a Python program that checks whether a given number is a **palindrome** using loops.

### Program

```python
num = int(input("Enter a number: "))
temp = num
rev = 0
while temp > 0:
    rev = (10 * rev) + temp % 10
    temp = temp // 10

if rev == num:
    print(num, "is a palindrome")
else:
    print(num, "is not a palindrome")
```

### Output

```text
Enter a number: 121
121 is a palindrome
```

### Result

Thus, the Python program to check whether a given number is a palindrome using a while loop was written, executed, and verified successfully.
