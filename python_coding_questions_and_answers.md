# Python Coding Questions and Answers

This file will store coding-related Python questions.

Format:
- I ask one coding question.
- You answer.
- I check whether your answer is right or not.
- I add only my final answer.
- I include code examples where needed.

## Question 1: How do you write a Python program to print `"Hello, World!"`?
To print text in Python, we use the `print()` function. The text must be written inside quotation marks because it is a string. When the program runs, Python displays that string on the screen.

```python
print("Hello, World!")
```

## Question 2: How do you write a Python program to take a user's name as input and print `Hello, <name>`?
To take input from a user in Python, we use the `input()` function. The entered value is stored in a variable, and then we use the `print()` function to display a greeting. This is one of the most basic examples of using input, variables, and output together in a Python program.

```python
name = input("Enter your name: ")
print("Hello,", name)
```

## Question 3: How do you write a Python program to add two numbers entered by the user?
To add two numbers entered by the user, we first take both values using the `input()` function. Since `input()` returns data as a string, we convert the values into integers using `int()`. After that, we add the two numbers and print the result. This program shows how to combine input, type conversion, arithmetic operations, and output in Python.

```python
first_number = int(input("Enter your first number: "))
second_number = int(input("Enter your second number: "))

sum_result = first_number + second_number
print("Sum:", sum_result)
```

## Question 4: How do you write a Python program to check whether a number is even or odd?
To check whether a number is even or odd, we first take the number as input and convert it into an integer. Then we use the modulus operator `%` to find the remainder when the number is divided by `2`. If the remainder is `0`, the number is even. Otherwise, it is odd. This is a common example of using input, conditional statements, and arithmetic operators in Python.

```python
number = int(input("Enter your number: "))

if number % 2 == 0:
    print("Even")
else:
    print("Odd")
```

## Question 5: How do you write a Python program to find the largest of two numbers?
To find the largest of two numbers, we first take both numbers as input from the user and convert them into integers. Then we compare them using an `if-else` statement. If the first number is greater than the second, the first number is the largest; otherwise, the second number is the largest. This program helps practice comparison operators and decision-making in Python.

```python
first_number = int(input("Enter the first number: "))
second_number = int(input("Enter the second number: "))

if first_number > second_number:
    print("Largest number is:", first_number)
else:
    print("Largest number is:", second_number)
```

## Question 6: How do you write a Python program to print numbers from `1` to `10` using a `for` loop?
To print numbers from `1` to `10` using a `for` loop, we commonly use the `range()` function. In Python, `range(1, 11)` starts from `1` and stops before `11`, which means it prints numbers from `1` through `10`. This is a basic example of iteration in Python and helps in understanding loops clearly.

```python
for number in range(1, 11):
    print(number)
```

## Question 7: How do you write a Python program to print numbers from `10` to `1` using a `while` loop?
To print numbers from `10` to `1` using a `while` loop, we first initialize a variable with the value `10`. Then we run the loop as long as the value is greater than or equal to `1`. Inside the loop, we print the current value and decrease it by `1` each time. This example helps in understanding loop control and how a `while` loop works with conditions.

```python
number = 10

while number >= 1:
    print(number)
    number -= 1
```

## Question 8: How do you write a Python program to find the sum of numbers from `1` to `n`?
To find the sum of numbers from `1` to `n`, we first take the value of `n` from the user and convert it into an integer. Then we use a loop to add each number from `1` up to `n` into a running total. At the end, we print the final sum. This program is useful for practicing loops, variables, arithmetic operations, and accumulation in Python.

```python
n = int(input("Enter a number: "))

total = 0
i = 1

while i <= n:
    total = total + i
    i += 1

print("Sum:", total)
```

## Question 9: How do you write a Python program to find the factorial of a number?
The factorial of a number is the product of all positive integers from `1` to that number. For example, the factorial of `5` is `5 * 4 * 3 * 2 * 1`, which is `120`. To write this program in Python, we take a number as input, use a loop to multiply the numbers one by one, and store the result in a variable. This program is useful for understanding loops and multiplication-based logic.

```python
number = int(input("Enter a number: "))

factorial = 1
i = 1

while i <= number:
    factorial = factorial * i
    i += 1

print("Factorial:", factorial)
```

## Question 10: How do you write a Python program to check whether a number is prime or not?
A prime number is a number greater than `1` that is divisible only by `1` and itself. To check whether a number is prime, we test if it has any divisor other than `1` and the number itself. If we find such a divisor, the number is not prime. Otherwise, it is prime. This program helps in understanding loops, conditions, and divisibility logic in Python.

```python
number = int(input("Enter a number: "))

if number <= 1:
    print("Not Prime")
else:
    is_prime = True

    for i in range(2, number):
        if number % i == 0:
            is_prime = False
            break

    if is_prime:
        print("Prime")
    else:
        print("Not Prime")
```
