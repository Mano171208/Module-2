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

```python
def result(a, b):
    mod = a % b
    print("Modulo result:", mod)

x = int(input("Enter first number: "))
y = int(input("Enter second number: "))
result(x, y)
```

## Output

```text
Enter first number: 17
Enter second number: 5
Modulo result: 2
```

## Result

Thus, the Python program using a function to compute and display the modulo of two numbers was written, executed, and verified successfully.
