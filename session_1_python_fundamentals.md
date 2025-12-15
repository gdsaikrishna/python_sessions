# Session 1: Python Fundamentals - Getting Started

## Session Overview

**Duration:** 2-3 hours

**Objective:** Learn Python basics including variables, data types, operators, and I/O operations to write simple Python programs.

---

## 1. Variables and Data Types

### What is a Variable?

A variable is a container that stores data values. Think of it as a labeled box where you can store information.

### Variable Naming Rules

* Must start with a letter or underscore (_)
* Can contain letters, numbers, and underscores
* Case-sensitive (`name` and `Name` are different)
* Cannot use Python keywords (like `if`, `for`, `while`)

### Best Practices for Naming

```python
# Good variable names (descriptive and clear)
user_name = "John"
total_price = 100.50
is_active = True
test_count = 5

# Poor variable names (avoid these)
x = "John"  # Not descriptive
n = 100.50  # Unclear meaning
b = True    # What does 'b' represent?
```

### Data Types in Python

#### 1. Integer (int)

Whole numbers without decimal points.

```python
age = 25
test_cases_passed = 42
negative_number = -10

# Operations with integers
print(type(age))  # Output: <class 'int'>
```

#### 2. Float (float)

Numbers with decimal points.

```python
price = 99.99
temperature = 36.6
pi_value = 3.14159

# Operations with floats
print(type(price))  # Output: <class 'float'>
```

#### 3. String (str)

Text data enclosed in quotes (single or double).

```python
name = "Alice"
test_status = 'PASSED'
message = "Hello, World!"
multi_line = """This is a
multi-line string"""

# String operations
print(type(name))  # Output: <class 'str'>
print(len(message))  # Length of string: 13
```

#### 4. Boolean (bool)

Represents True or False values (note the capital T and F).

```python
is_test_passed = True
has_errors = False
is_logged_in = True

# Boolean in conditions
print(type(is_test_passed))  # Output: <class 'bool'>
```

### Type Conversion (Casting)

Converting one data type to another.

```python
# String to Integer
age_str = "25"
age_int = int(age_str)
print(age_int + 5)  # Output: 30

# Integer to String
count = 100
count_str = str(count)
print("Test count: " + count_str)  # Output: Test count: 100

# String to Float
price_str = "99.99"
price_float = float(price_str)
print(price_float * 2)  # Output: 199.98

# Integer to Float
num = 10
num_float = float(num)
print(num_float)  # Output: 10.0

# Float to Integer (truncates decimal)
value = 10.99
value_int = int(value)
print(value_int)  # Output: 10
```

---

## 2. Basic Operators

### Arithmetic Operators

Perform mathematical operations.

```python
a = 10
b = 3

# Addition
result = a + b
print(f"{a} + {b} = {result}")  # Output: 10 + 3 = 13

# Subtraction
result = a - b
print(f"{a} - {b} = {result}")  # Output: 10 - 3 = 7

# Multiplication
result = a * b
print(f"{a} * {b} = {result}")  # Output: 10 * 3 = 30

# Division (returns float)
result = a / b
print(f"{a} / {b} = {result}")  # Output: 10 / 3 = 3.3333...

# Floor Division (returns integer, rounded down)
result = a // b
print(f"{a} // {b} = {result}")  # Output: 10 // 3 = 3

# Modulus (remainder)
result = a % b
print(f"{a} % {b} = {result}")  # Output: 10 % 3 = 1

# Exponentiation (power)
result = a ** b
print(f"{a} ** {b} = {result}")  # Output: 10 ** 3 = 1000
```

**Testing Use Case Example:**

```python
# Calculate pass percentage
total_tests = 100
passed_tests = 87

pass_percentage = (passed_tests / total_tests) * 100
print(f"Pass Percentage: {pass_percentage}%")  # Output: 87.0%
```

### Comparison Operators

Compare values and return True or False.

```python
x = 10
y = 5

# Equal to
print(x == y)  # Output: False

# Not equal to
print(x != y)  # Output: True

# Greater than
print(x > y)   # Output: True

# Less than
print(x < y)   # Output: False

# Greater than or equal to
print(x >= 10) # Output: True

# Less than or equal to
print(y <= 5)  # Output: True
```

**Testing Use Case Example:**

```python
expected_result = 200
actual_result = 200

# Assertion check
is_test_passed = expected_result == actual_result
print(f"Test Passed: {is_test_passed}")  # Output: True
```

### Logical Operators

Combine conditional statements.

```python
# AND operator (both conditions must be True)
age = 25
has_license = True
can_drive = age >= 18 and has_license
print(f"Can drive: {can_drive}")  # Output: True

# OR operator (at least one condition must be True)
is_weekend = False
is_holiday = True
can_rest = is_weekend or is_holiday
print(f"Can rest: {can_rest}")  # Output: True

# NOT operator (reverses the boolean value)
is_raining = False
go_outside = not is_raining
print(f"Go outside: {go_outside}")  # Output: True
```

**Testing Use Case Example:**

```python
status_code = 200
response_time = 150  # milliseconds

# Test passes if status is 200 AND response time is under 200ms
test_passed = status_code == 200 and response_time < 200
print(f"Performance Test Passed: {test_passed}")  # Output: True
```

### Assignment Operators

Shorthand for variable assignment.

```python
# Basic assignment
count = 10

# Add and assign
count += 5  # Same as: count = count + 5
print(count)  # Output: 15

# Subtract and assign
count -= 3  # Same as: count = count - 3
print(count)  # Output: 12

# Multiply and assign
count *= 2  # Same as: count = count * 2
print(count)  # Output: 24

# Divide and assign
count /= 4  # Same as: count = count / 4
print(count)  # Output: 6.0
```

---

## 3. Input/Output Operations

### Output with print()

Display information to the console.

```python
# Simple print
print("Hello, World!")

# Print multiple values
name = "Alice"
age = 25
print("Name:", name, "Age:", age)  # Output: Name: Alice Age: 25

# Print with separator
print("Test", "Automation", "Python", sep="-")  # Output: Test-Automation-Python

# Print without newline
print("Loading", end="...")
print("Done!")  # Output: Loading...Done!

# Formatted strings (f-strings) - Recommended!
user = "Bob"
score = 95
print(f"User {user} scored {score} points")  # Output: User Bob scored 95 points

# Format numbers
price = 123.456
print(f"Price: ${price:.2f}")  # Output: Price: $123.46
```

### Input with input()

Get data from the user.

```python
# Basic input (always returns a string)
name = input("Enter your name: ")
print(f"Hello, {name}!")

# Input with type conversion
age = int(input("Enter your age: "))
print(f"You will be {age + 1} next year")

# Multiple inputs
print("Enter your full name:")
first_name = input("First name: ")
last_name = input("Last name: ")
print(f"Welcome, {first_name} {last_name}!")

# Input validation example
try:
    count = int(input("Enter number of test cases: "))
    print(f"Running {count} tests...")
except ValueError:
    print("Error: Please enter a valid number")
```

---

## 4. Writing and Running Python Scripts

### Creating Your First Script

**Step 1:** Create a new file called `hello.py`

```python
# hello.py
# This is a comment - it's not executed

# Print a welcome message
print("Welcome to Python Programming!")

# Get user input
name = input("What's your name? ")

# Display personalized message
print(f"Hello, {name}! Let's learn Python together.")
```

**Step 2:** Run the script

* Open terminal/command prompt
* Navigate to the folder containing `hello.py`
* Run: `python hello.py` or `python3 hello.py`

### Script Best Practices

```python
# Always add comments to explain your code
# Use descriptive variable names
# Keep your code organized

# Example: Test Result Calculator
print("=" * 40)
print("Test Results Calculator")
print("=" * 40)

# Get input
total_tests = int(input("Enter total number of tests: "))
passed_tests = int(input("Enter number of passed tests: "))

# Calculate results
failed_tests = total_tests - passed_tests
pass_rate = (passed_tests / total_tests) * 100

# Display results
print("\n--- Results ---")
print(f"Total Tests: {total_tests}")
print(f"Passed: {passed_tests}")
print(f"Failed: {failed_tests}")
print(f"Pass Rate: {pass_rate:.2f}%")

# Determine status
if pass_rate >= 90:
    status = "EXCELLENT"
elif pass_rate >= 75:
    status = "GOOD"
else:
    status = "NEEDS IMPROVEMENT"

print(f"Status: {status}")
```

---

## 5. Hands-On: Simple Calculator Program

### Calculator - Version 1 (Basic)

```python
# simple_calculator.py

print("=" * 30)
print("  Simple Calculator  ")
print("=" * 30)

# Get input from user
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Perform calculations
addition = num1 + num2
subtraction = num1 - num2
multiplication = num1 * num2
division = num1 / num2 if num2 != 0 else "Cannot divide by zero"

# Display results
print("\n--- Results ---")
print(f"{num1} + {num2} = {addition}")
print(f"{num1} - {num2} = {subtraction}")
print(f"{num1} × {num2} = {multiplication}")
print(f"{num1} ÷ {num2} = {division}")
```

### Calculator - Version 2 (With Operation Choice)

```python
# calculator_v2.py

print("=" * 30)
print("  Calculator v2.0  ")
print("=" * 30)

# Display menu
print("\nOperations:")
print("1. Addition (+)")
print("2. Subtraction (-)")
print("3. Multiplication (×)")
print("4. Division (÷)")
print("5. Modulus (%)")
print("6. Exponent (**)")

# Get user input
operation = input("\nSelect operation (1-6): ")
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Perform selected operation
result = 0
operation_symbol = ""

if operation == "1":
    result = num1 + num2
    operation_symbol = "+"
elif operation == "2":
    result = num1 - num2
    operation_symbol = "-"
elif operation == "3":
    result = num1 * num2
    operation_symbol = "×"
elif operation == "4":
    if num2 != 0:
        result = num1 / num2
        operation_symbol = "÷"
    else:
        print("Error: Cannot divide by zero!")
        exit()
elif operation == "5":
    result = num1 % num2
    operation_symbol = "%"
elif operation == "6":
    result = num1 ** num2
    operation_symbol = "**"
else:
    print("Invalid operation selected!")
    exit()

# Display result
print(f"\nResult: {num1} {operation_symbol} {num2} = {result}")
```

---

## 6. Common Mistakes to Avoid

### 1. Variable Name Errors

```python
# Wrong
2name = "Alice"  # Cannot start with number
my-name = "Bob"  # Cannot use hyphen
class = "Python"  # Cannot use reserved keywords

# Correct
name2 = "Alice"
my_name = "Bob"
class_name = "Python"
```

### 2. Type Mismatch

```python
# Wrong
age = "25"
next_year = age + 1  # Error: can't add string and integer

# Correct
age = int("25")
next_year = age + 1  # Works: 26
```

### 3. Division by Zero

```python
# Wrong
result = 10 / 0  # ZeroDivisionError

# Correct
divisor = 0
if divisor != 0:
    result = 10 / divisor
else:
    print("Cannot divide by zero")
```

### 4. String Concatenation

```python
# Wrong
count = 5
message = "Count: " + count  # Error: can't concatenate str and int

# Correct
count = 5
message = "Count: " + str(count)
# Or better:
message = f"Count: {count}"
```

---

## 7. Practice Exercises

### Exercise 1: Temperature Converter

Create a program that converts Celsius to Fahrenheit.
Formula: F = (C × 9/5) + 32

```python
# Your code here
celsius = float(input("Enter temperature in Celsius: "))
# Complete the conversion and display result
```

### Exercise 2: BMI Calculator

Calculate Body Mass Index (BMI).
Formula: BMI = weight(kg) / (height(m))²

```python
# Your code here
weight = float(input("Enter weight in kg: "))
height = float(input("Enter height in meters: "))
# Calculate and display BMI
```

### Exercise 3: Test Score Analyzer

Get 3 test scores, calculate average, and display pass/fail (passing score: 60).

```python
# Your code here
# Get 3 scores
# Calculate average
# Display result with pass/fail status
```

---

## 8. Assignment: Grade Calculator

**Problem Statement:**
Create a Python program that calculates a student's final grade based on multiple components.

**Requirements:**

1. Get the following inputs from the user:
   * Assignment score (out of 100)
   * Mid-term exam score (out of 100)
   * Final exam score (out of 100)
   * Participation score (out of 100)
2. Calculate the final grade using these weights:
   * Assignments: 30%
   * Mid-term: 25%
   * Final exam: 35%
   * Participation: 10%
3. Display:
   * Individual scores
   * Weighted final grade
   * Letter grade based on:
     * A: 90-100
     * B: 80-89
     * C: 70-79
     * D: 60-69
     * F: Below 60
4. Add input validation:
   * Ensure all scores are between 0 and 100
   * Display error message if invalid input

**Sample Output:**

```
===== Grade Calculator =====

Enter Assignment Score (0-100): 85
Enter Mid-term Score (0-100): 78
Enter Final Exam Score (0-100): 92
Enter Participation Score (0-100): 88

----- Results -----
Assignment: 85 (Weight: 30%)
Mid-term: 78 (Weight: 25%)
Final Exam: 92 (Weight: 35%)
Participation: 88 (Weight: 10%)

Final Grade: 86.15
Letter Grade: B

Status: PASSED
```

**Bonus Challenges:**

1. Add a feature to check if the student is on the Dean's List (grade >= 85)
2. Calculate and display how many points needed to reach the next letter grade
3. Format the output to show exactly 2 decimal places

---

## 9. Key Takeaways

✅ **Variables** store data and must follow naming rules

✅  **Data types** : int, float, str, bool

✅ **Type conversion** helps convert between data types

✅  **Operators** : arithmetic, comparison, logical

✅ **input()** gets user input (returns string)

✅ **print()** displays output

✅ **f-strings** are the best way to format output

✅ Always validate user input in real applications

---

## 10. Additional Resources

**Practice Platforms:**

* HackerRank Python Basics
* LeetCode Easy Problems
* Python.org Tutorial

**Next Session Preview:**
In Session 2, we'll learn about control flow (if/else, loops) and data structures (lists, dictionaries) which are crucial for automation testing!

---

## Quick Reference Card

```python
# Variable assignment
variable_name = value

# Data types
int_num = 42
float_num = 3.14
text = "Hello"
is_true = True

# Operators
+, -, *, /, //, %, **       # Arithmetic
==, !=, >, <, >=, <=        # Comparison
and, or, not                # Logical

# Input/Output
name = input("Enter: ")     # Input (string)
print(f"Hello {name}")      # Output (f-string)

# Type conversion
int(x), float(x), str(x), bool(x)
```

---

**End of Session 1**

*Questions? Issues? Make notes and we'll discuss in the next session!*
