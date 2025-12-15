# Session 2: Control Flow and Data Structures

## Session Overview

**Duration:** 2-3 hours

**Objective:** Master control flow statements and Python's core data structures to write efficient automation test scripts.

**Prerequisites:** Session 1 - Variables, operators, and basic I/O

---

## 1. Conditional Statements (if, elif, else)

### What are Conditional Statements?

Conditional statements allow your program to make decisions and execute different code based on conditions.

### Basic if Statement

```python
# Simple if statement
age = 18
if age >= 18:
    print("You are eligible to vote")

# if with else
temperature = 30
if temperature > 25:
    print("It's a hot day")
else:
    print("It's a pleasant day")
```

### if-elif-else Chain

```python
# Multiple conditions
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"Your grade is: {grade}")
```

**Important:** Python checks conditions from top to bottom and stops at the first True condition.

### Nested if Statements

```python
# Checking multiple conditions
username = "admin"
password = "pass123"

if username == "admin":
    if password == "pass123":
        print("Login successful")
    else:
        print("Incorrect password")
else:
    print("User not found")
```

### Testing Use Case: HTTP Status Code Checker

```python
# Practical example for API testing
status_code = 200

if status_code == 200:
    print("✓ Success: Request completed successfully")
elif status_code == 201:
    print("✓ Success: Resource created")
elif status_code == 400:
    print("✗ Client Error: Bad request")
elif status_code == 401:
    print("✗ Client Error: Unauthorized")
elif status_code == 404:
    print("✗ Client Error: Not found")
elif status_code == 500:
    print("✗ Server Error: Internal server error")
else:
    print(f"Status code: {status_code}")
```

### Short-hand if (Ternary Operator)

```python
# Syntax: value_if_true if condition else value_if_false

age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)  # Output: Adult

# Testing example
test_result = "PASS" if actual == expected else "FAIL"

# Can also be used in assignments
max_value = a if a > b else b
```

### Multiple Conditions with Logical Operators

```python
# Using 'and' - all conditions must be True
age = 25
has_license = True

if age >= 18 and has_license:
    print("You can drive")

# Using 'or' - at least one condition must be True
is_weekend = False
is_holiday = True

if is_weekend or is_holiday:
    print("You can relax!")

# Using 'not' - reverses the condition
is_raining = False
if not is_raining:
    print("You can go outside")

# Complex conditions
status_code = 200
response_time = 150

if status_code == 200 and response_time < 200:
    print("Test PASSED: Good performance")
elif status_code == 200 and response_time >= 200:
    print("Test FAILED: Slow response")
else:
    print("Test FAILED: Bad status code")
```

### Common Pitfalls

```python
# Wrong: Using = instead of ==
x = 5
if x = 5:  # SyntaxError!
    print("Five")

# Correct
if x == 5:
    print("Five")

# Wrong: Forgetting colon
if x == 5  # SyntaxError!
    print("Five")

# Correct
if x == 5:
    print("Five")

# Wrong: Incorrect indentation
if x == 5:
print("Five")  # IndentationError!

# Correct - must be indented
if x == 5:
    print("Five")
```

---

## 2. Loops

### for Loop

Used to iterate over a sequence (list, tuple, string, range, etc.)

#### Basic for Loop with range()

```python
# range(stop) - generates numbers from 0 to stop-1
for i in range(5):
    print(i)
# Output: 0, 1, 2, 3, 4

# range(start, stop) - generates numbers from start to stop-1
for i in range(1, 6):
    print(i)
# Output: 1, 2, 3, 4, 5

# range(start, stop, step) - generates with custom increment
for i in range(0, 11, 2):
    print(i)
# Output: 0, 2, 4, 6, 8, 10

# Countdown
for i in range(10, 0, -1):
    print(i)
# Output: 10, 9, 8, 7, 6, 5, 4, 3, 2, 1
```

#### Iterating Over Strings

```python
# Loop through each character
text = "Python"
for char in text:
    print(char)
# Output: P, y, t, h, o, n (each on new line)

# Testing example: Check if password contains number
password = "Pass123"
has_number = False

for char in password:
    if char.isdigit():
        has_number = True
        break

print(f"Password contains number: {has_number}")
```

#### Nested for Loops

```python
# Multiplication table
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} × {j} = {i*j}")
    print("---")

# Testing example: Test all browser-device combinations
browsers = ["Chrome", "Firefox", "Safari"]
devices = ["Desktop", "Mobile"]

for browser in browsers:
    for device in devices:
        print(f"Testing on {browser} - {device}")
```

### while Loop

Executes as long as a condition is True.

```python
# Basic while loop
count = 0
while count < 5:
    print(f"Count: {count}")
    count += 1

# Be careful! Infinite loop if condition never becomes False
# while True:
#     print("This runs forever!")  # Use Ctrl+C to stop

# While loop with user input
attempts = 0
max_attempts = 3

while attempts < max_attempts:
    password = input("Enter password: ")
    if password == "secret":
        print("Access granted")
        break
    else:
        attempts += 1
        print(f"Wrong password. {max_attempts - attempts} attempts left")

if attempts == max_attempts:
    print("Account locked")
```

### break Statement

Exits the loop immediately.

```python
# Finding a value
numbers = [1, 5, 8, 12, 15, 20]
target = 12

for num in numbers:
    if num == target:
        print(f"Found {target}!")
        break
    print(f"Checking {num}...")

# Testing example: Stop on first failure
test_results = ["PASS", "PASS", "FAIL", "PASS"]

for i, result in enumerate(test_results, 1):
    if result == "FAIL":
        print(f"Test {i} failed. Stopping execution.")
        break
    print(f"Test {i}: {result}")
```

### continue Statement

Skips the current iteration and moves to the next one.

```python
# Skip even numbers
for i in range(1, 11):
    if i % 2 == 0:
        continue
    print(i)
# Output: 1, 3, 5, 7, 9

# Testing example: Skip empty test cases
test_cases = ["test_login", "", "test_signup", "", "test_logout"]

for test in test_cases:
    if test == "":
        continue
    print(f"Executing: {test}")
```

### else with Loops

The else block executes when the loop completes normally (not broken by break).

```python
# With for loop
numbers = [1, 3, 5, 7, 9]
target = 4

for num in numbers:
    if num == target:
        print(f"Found {target}")
        break
else:
    print(f"{target} not found in the list")

# With while loop
attempts = 0
max_attempts = 3
logged_in = False

while attempts < max_attempts:
    password = input("Enter password: ")
    if password == "correct":
        logged_in = True
        break
    attempts += 1
else:
    if not logged_in:
        print("Max attempts reached. Account locked.")
```

---

## 3. Lists

### What is a List?

An ordered, mutable (changeable) collection of items. Lists can contain different data types.

### Creating Lists

```python
# Empty list
empty_list = []

# List with items
numbers = [1, 2, 3, 4, 5]
names = ["Alice", "Bob", "Charlie"]
mixed = [1, "two", 3.0, True]

# List of test cases
test_cases = ["test_login", "test_signup", "test_logout"]
status_codes = [200, 201, 404, 500]
```

### Accessing List Elements

```python
fruits = ["apple", "banana", "cherry", "date"]

# Indexing (starts at 0)
print(fruits[0])   # apple
print(fruits[1])   # banana
print(fruits[-1])  # date (last item)
print(fruits[-2])  # cherry (second from last)

# Slicing [start:stop:step]
print(fruits[1:3])    # ['banana', 'cherry']
print(fruits[:2])     # ['apple', 'banana'] (from start)
print(fruits[2:])     # ['cherry', 'date'] (to end)
print(fruits[::2])    # ['apple', 'cherry'] (every 2nd item)
print(fruits[::-1])   # ['date', 'cherry', 'banana', 'apple'] (reversed)
```

### Modifying Lists

```python
# Changing values
colors = ["red", "blue", "green"]
colors[1] = "yellow"
print(colors)  # ['red', 'yellow', 'green']

# Adding elements
colors.append("purple")        # Add to end
print(colors)  # ['red', 'yellow', 'green', 'purple']

colors.insert(1, "orange")     # Insert at index 1
print(colors)  # ['red', 'orange', 'yellow', 'green', 'purple']

colors.extend(["pink", "brown"])  # Add multiple items
print(colors)  # ['red', 'orange', 'yellow', 'green', 'purple', 'pink', 'brown']

# Removing elements
colors.remove("yellow")        # Remove by value
print(colors)

popped = colors.pop()          # Remove and return last item
print(f"Removed: {popped}")

popped = colors.pop(0)         # Remove and return item at index 0
print(f"Removed: {popped}")

del colors[0]                  # Delete by index
print(colors)

colors.clear()                 # Remove all items
print(colors)  # []
```

### List Methods

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

# Sorting
numbers.sort()                 # Sort in place
print(numbers)                 # [1, 1, 2, 3, 4, 5, 6, 9]

numbers.sort(reverse=True)     # Sort descending
print(numbers)                 # [9, 6, 5, 4, 3, 2, 1, 1]

# Reverse
numbers.reverse()
print(numbers)                 # [1, 1, 2, 3, 4, 5, 6, 9]

# Count occurrences
count = numbers.count(1)
print(f"1 appears {count} times")  # 2

# Find index
index = numbers.index(5)
print(f"5 is at index {index}")    # 5

# Length
print(f"Length: {len(numbers)}")   # 8

# Check if item exists
if 4 in numbers:
    print("4 is in the list")

# Copy a list
numbers_copy = numbers.copy()
# or
numbers_copy = numbers[:]
```

### Iterating Over Lists

```python
# Method 1: Simple iteration
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# Method 2: With index using enumerate()
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")

# Method 3: With index using range()
for i in range(len(fruits)):
    print(f"{i}: {fruits[i]}")

# Testing example
test_results = ["PASS", "FAIL", "PASS", "PASS"]
failed_count = 0

for result in test_results:
    if result == "FAIL":
        failed_count += 1

print(f"Failed tests: {failed_count}")
```

---

## 4. Tuples

### What is a Tuple?

An ordered, immutable (unchangeable) collection of items. Use tuples for data that shouldn't change.

### Creating Tuples

```python
# Empty tuple
empty_tuple = ()

# Tuple with items
coordinates = (10, 20)
person = ("Alice", 25, "Engineer")

# Single item tuple (note the comma)
single = (42,)  # Comma is required
not_tuple = (42)  # This is just an integer

# Testing example
test_config = ("localhost", 8080, "http")
```

### Accessing Tuple Elements

```python
person = ("Bob", 30, "Developer", "New York")

# Indexing
print(person[0])   # Bob
print(person[-1])  # New York

# Slicing
print(person[1:3])  # (30, 'Developer')

# Unpacking
name, age, job, city = person
print(f"{name} is a {age}-year-old {job} from {city}")

# Partial unpacking with *
first, *rest = person
print(first)  # Bob
print(rest)   # [30, 'Developer', 'New York']
```

### Tuple Methods

```python
numbers = (1, 2, 3, 2, 4, 2, 5)

# Count
count = numbers.count(2)
print(f"2 appears {count} times")  # 3

# Index
index = numbers.index(4)
print(f"4 is at index {index}")   # 4

# Length
print(len(numbers))  # 7

# Check membership
if 3 in numbers:
    print("3 is in the tuple")
```

### Why Use Tuples?

```python
# 1. Tuples are immutable - safer for constants
BROWSER_SIZES = (1920, 1080)
# BROWSER_SIZES[0] = 1024  # Error! Can't modify

# 2. Can be used as dictionary keys (lists cannot)
locations = {
    (40.7128, -74.0060): "New York",
    (51.5074, -0.1278): "London"
}

# 3. Slightly faster than lists for large data
# 4. Return multiple values from functions
def get_test_stats():
    return (100, 95, 5, 0)  # total, passed, failed, skipped

total, passed, failed, skipped = get_test_stats()
```

---

## 5. Sets

### What is a Set?

An unordered collection of unique items. Sets automatically remove duplicates.

### Creating Sets

```python
# Empty set (note: {} creates an empty dict, not set)
empty_set = set()

# Set with items
numbers = {1, 2, 3, 4, 5}
fruits = {"apple", "banana", "cherry"}

# Creating from list (removes duplicates)
numbers_list = [1, 2, 2, 3, 3, 3, 4]
unique_numbers = set(numbers_list)
print(unique_numbers)  # {1, 2, 3, 4}

# Testing example: unique error types
errors = {"404", "500", "404", "403", "500"}
unique_errors = set(errors)
print(unique_errors)  # {'404', '500', '403'}
```

### Set Operations

```python
# Adding elements
colors = {"red", "blue"}
colors.add("green")
print(colors)  # {'red', 'blue', 'green'}

# Adding multiple elements
colors.update(["yellow", "purple"])
print(colors)  # {'red', 'blue', 'green', 'yellow', 'purple'}

# Removing elements
colors.remove("blue")     # Raises error if not found
colors.discard("orange")  # No error if not found
popped = colors.pop()     # Remove random element
colors.clear()            # Remove all

# Set operations
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# Union (all unique elements from both)
union = set1 | set2
print(union)  # {1, 2, 3, 4, 5, 6}

# Intersection (common elements)
intersection = set1 & set2
print(intersection)  # {3, 4}

# Difference (in set1 but not in set2)
difference = set1 - set2
print(difference)  # {1, 2}

# Symmetric difference (in either, but not both)
sym_diff = set1 ^ set2
print(sym_diff)  # {1, 2, 5, 6}
```

### Set Methods

```python
browsers_tested = {"Chrome", "Firefox", "Safari"}
browsers_required = {"Chrome", "Firefox", "Edge", "Safari"}

# Check subset
is_subset = browsers_tested.issubset(browsers_required)
print(f"All required browsers tested: {is_subset}")

# Check superset
is_superset = browsers_required.issuperset(browsers_tested)
print(f"Tested includes all required: {is_superset}")

# Check disjoint (no common elements)
set1 = {1, 2, 3}
set2 = {4, 5, 6}
print(set1.isdisjoint(set2))  # True
```

### When to Use Sets

```python
# 1. Remove duplicates
test_ids = [101, 102, 103, 102, 101, 104]
unique_tests = list(set(test_ids))
print(unique_tests)

# 2. Membership testing (faster than lists for large data)
valid_users = {"alice", "bob", "charlie"}
user = "alice"
if user in valid_users:  # Very fast lookup
    print("Valid user")

# 3. Find common/unique elements
passed_tests_day1 = {"test1", "test2", "test3"}
passed_tests_day2 = {"test2", "test3", "test4"}

always_passing = passed_tests_day1 & passed_tests_day2
print(f"Always passing: {always_passing}")

flaky_tests = passed_tests_day1 ^ passed_tests_day2
print(f"Flaky tests: {flaky_tests}")
```

---

## 6. Dictionaries

### What is a Dictionary?

An unordered collection of key-value pairs. Keys must be unique and immutable.

### Creating Dictionaries

```python
# Empty dictionary
empty_dict = {}

# Dictionary with items
person = {
    "name": "Alice",
    "age": 25,
    "city": "New York"
}

# Using dict() constructor
person2 = dict(name="Bob", age=30, city="London")

# Testing example: test results
test_results = {
    "test_login": "PASS",
    "test_signup": "PASS",
    "test_logout": "FAIL"
}

# API response
api_response = {
    "status_code": 200,
    "message": "Success",
    "data": {
        "user_id": 123,
        "username": "alice"
    }
}
```

### Accessing Dictionary Elements

```python
person = {
    "name": "Alice",
    "age": 25,
    "city": "New York",
    "email": "alice@example.com"
}

# Access by key
print(person["name"])    # Alice
print(person["age"])     # 25

# Using get() - safer (returns None if key doesn't exist)
print(person.get("name"))       # Alice
print(person.get("phone"))      # None
print(person.get("phone", "N/A"))  # N/A (default value)

# Get all keys
print(person.keys())    # dict_keys(['name', 'age', 'city', 'email'])

# Get all values
print(person.values())  # dict_values(['Alice', 25, 'New York', 'alice@example.com'])

# Get all key-value pairs
print(person.items())   # dict_items([('name', 'Alice'), ...])
```

### Modifying Dictionaries

```python
student = {"name": "Bob", "age": 20}

# Adding/updating entries
student["grade"] = "A"        # Add new key
student["age"] = 21           # Update existing key
print(student)  # {'name': 'Bob', 'age': 21, 'grade': 'A'}

# Update multiple items
student.update({"city": "Boston", "major": "CS"})
print(student)

# Removing entries
del student["grade"]          # Delete by key
age = student.pop("age")      # Remove and return value
print(f"Removed age: {age}")

last_item = student.popitem() # Remove and return last item
print(f"Removed: {last_item}")

student.clear()               # Remove all items
```

### Iterating Over Dictionaries

```python
test_scores = {
    "test_login": 95,
    "test_signup": 100,
    "test_checkout": 87,
    "test_payment": 92
}

# Iterate over keys
for test in test_scores:
    print(test)

# Iterate over keys explicitly
for test in test_scores.keys():
    print(test)

# Iterate over values
for score in test_scores.values():
    print(score)

# Iterate over key-value pairs
for test, score in test_scores.items():
    print(f"{test}: {score}")

# Example: Calculate average score
total = sum(test_scores.values())
average = total / len(test_scores)
print(f"Average score: {average}")
```

### Dictionary Comprehension

```python
# Create dictionary from range
squares = {x: x**2 for x in range(1, 6)}
print(squares)  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# Filter dictionary
test_results = {
    "test1": "PASS",
    "test2": "FAIL",
    "test3": "PASS",
    "test4": "FAIL"
}

failed_tests = {k: v for k, v in test_results.items() if v == "FAIL"}
print(failed_tests)  # {'test2': 'FAIL', 'test4': 'FAIL'}

# Transform values
prices = {"apple": 1.5, "banana": 0.8, "cherry": 2.0}
discounted = {item: price * 0.9 for item, price in prices.items()}
print(discounted)
```

### Nested Dictionaries

```python
# Test suite results
test_suite = {
    "login_tests": {
        "test_valid_login": "PASS",
        "test_invalid_password": "PASS",
        "test_empty_fields": "PASS"
    },
    "signup_tests": {
        "test_new_user": "PASS",
        "test_existing_email": "FAIL",
        "test_weak_password": "PASS"
    }
}

# Accessing nested values
print(test_suite["login_tests"]["test_valid_login"])  # PASS

# Iterating nested dictionary
for suite, tests in test_suite.items():
    print(f"\n{suite}:")
    for test, result in tests.items():
        print(f"  {test}: {result}")
```

---

## 7. List Comprehensions

### What are List Comprehensions?

A concise way to create lists based on existing lists or other iterables.

### Basic Syntax

```python
# Traditional way
squares = []
for x in range(1, 6):
    squares.append(x**2)
print(squares)  # [1, 4, 9, 16, 25]

# List comprehension way
squares = [x**2 for x in range(1, 6)]
print(squares)  # [1, 4, 9, 16, 25]

# General syntax: [expression for item in iterable]
```

### List Comprehensions with Conditions

```python
# Filter even numbers
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
evens = [x for x in numbers if x % 2 == 0]
print(evens)  # [2, 4, 6, 8, 10]

# Convert to uppercase
names = ["alice", "bob", "charlie"]
upper_names = [name.upper() for name in names]
print(upper_names)  # ['ALICE', 'BOB', 'CHARLIE']

# Testing example: Extract failed tests
test_results = [
    ("test1", "PASS"),
    ("test2", "FAIL"),
    ("test3", "PASS"),
    ("test4", "FAIL")
]
failed = [test for test, result in test_results if result == "FAIL"]
print(failed)  # ['test2', 'test4']
```

### if-else in List Comprehensions

```python
# Syntax: [expression_if_true if condition else expression_if_false for item in iterable]

numbers = [1, 2, 3, 4, 5]
labels = ["Even" if x % 2 == 0 else "Odd" for x in numbers]
print(labels)  # ['Odd', 'Even', 'Odd', 'Even', 'Odd']

# Testing example: Mark pass/fail based on score
scores = [85, 92, 58, 73, 95, 45]
results = ["PASS" if score >= 60 else "FAIL" for score in scores]
print(results)  # ['PASS', 'PASS', 'FAIL', 'PASS', 'PASS', 'FAIL']
```

### Nested List Comprehensions

```python
# Create multiplication table
table = [[i*j for j in range(1, 4)] for i in range(1, 4)]
print(table)  # [[1, 2, 3], [2, 4, 6], [3, 6, 9]]

# Flatten a 2D list
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flattened = [num for row in matrix for num in row]
print(flattened)  # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Testing example: All browser-device combinations
browsers = ["Chrome", "Firefox"]
devices = ["Desktop", "Mobile"]
combinations = [f"{browser}-{device}" for browser in browsers for device in devices]
print(combinations)
# ['Chrome-Desktop', 'Chrome-Mobile', 'Firefox-Desktop', 'Firefox-Mobile']
```

### Set and Dictionary Comprehensions

```python
# Set comprehension
numbers = [1, 2, 2, 3, 3, 3, 4, 4, 4, 4]
unique_squares = {x**2 for x in numbers}
print(unique_squares)  # {1, 4, 9, 16}

# Dictionary comprehension
test_cases = ["test_login", "test_signup", "test_logout"]
test_status = {test: "NOT RUN" for test in test_cases}
print(test_status)
# {'test_login': 'NOT RUN', 'test_signup': 'NOT RUN', 'test_logout': 'NOT RUN'}

# Create dictionary from two lists
tests = ["test1", "test2", "test3"]
results = ["PASS", "FAIL", "PASS"]
test_results = {test: result for test, result in zip(tests, results)}
print(test_results)  # {'test1': 'PASS', 'test2': 'FAIL', 'test3': 'PASS'}
```

---

## 8. Hands-On: Data Manipulation Exercises

### Exercise 1: Test Result Analyzer

```python
# Given test results, analyze the data
test_results = [
    {"name": "test_login", "status": "PASS", "duration": 1.2},
    {"name": "test_signup", "status": "PASS", "duration": 2.5},
    {"name": "test_checkout", "status": "FAIL", "duration": 3.1},
    {"name": "test_payment", "status": "PASS", "duration": 1.8},
    {"name": "test_logout", "status": "FAIL", "duration": 0.9}
]

# Task 1: Count passed and failed tests
passed_count = 0
failed_count = 0

for test in test_results:
    if test["status"] == "PASS":
        passed_count += 1
    else:
        failed_count += 1

print(f"Passed: {passed_count}, Failed: {failed_count}")

# Task 2: Calculate average duration
total_duration = sum(test["duration"] for test in test_results)
avg_duration = total_duration / len(test_results)
print(f"Average duration: {avg_duration:.2f}s")

# Task 3: Get names of failed tests
failed_tests = [test["name"] for test in test_results if test["status"] == "FAIL"]
print(f"Failed tests: {failed_tests}")

# Task 4: Find slowest test
slowest = max(test_results, key=lambda x: x["duration"])
print(f"Slowest test: {slowest['name']} ({slowest['duration']}s)")
```

### Exercise 2: API Response Validator

```python
# Validate API responses
api_responses = [
    {"endpoint": "/users", "status": 200, "response_time": 150},
    {"endpoint": "/posts", "status": 200, "response_time": 180},
    {"endpoint": "/comments", "status": 404, "response_time": 50},
    {"endpoint": "/profile", "status": 500, "response_time": 300},
    {"endpoint": "/login", "status": 200, "response_time": 120}
]

# Task 1: Count successful responses (status 200)
successful = [r for r in api_responses if r["status"] == 200]
print(f"Successful requests: {len(successful)}/{len(api_responses)}")

# Task 2: Find responses with errors (status >= 400)
errors = [r for r in api_responses if r["status"] >= 400]
print(f"Error responses: {errors}")

# Task 3: Find slow endpoints (response_time > 200ms)
slow_endpoints = [r["endpoint"] for r in api_responses if r["response_time"] > 200]
print(f"Slow endpoints: {slow_endpoints}")

# Task 4: Calculate average response time for successful requests
if successful:
    avg_time = sum(r["response_time"] for r in successful) / len(successful)
    print(f"Average response time (200s): {avg_time:.2f}ms")
```

### Exercise 3: User Data Processing

```python
# Process user registration data
users = [
    {"username": "alice123", "email": "alice@test.com", "age": 25},
    {"username": "bob456", "email": "bob@test.com", "age": 17},
    {"username": "charlie789", "email": "charlie@example.com", "age": 30},
    {"username": "dave101", "email": "dave@test.com", "age": 16},
    {"username": "eve202", "email": "eve@example.com", "age": 22}
]

# Task 1: Filter adult users (age >= 18)
adults = [user for user in users if user["age"] >= 18]
print(f"Adult users: {len(adults)}")

# Task 2: Get all emails from test.com domain
test_emails = [user["email"] for user in users if "@test.com" in user["email"]]
print(f"Test domain emails: {test_emails}")

# Task 3: Create username to age mapping
username_age_map = {user["username"]: user["age"] for user in users}
print(username_age_map)

# Task 4: Find youngest and oldest users
youngest = min(users, key=lambda x: x["age"])
oldest = max(users, key=lambda x: x["age"])
print(f"Youngest: {youngest['username']} ({youngest['age']})")
print(f"Oldest: {oldest['username']} ({oldest['age']})")
```

### Exercise 4: Duplicate Removal and Sorting

```python
# Clean and organize test case IDs
test_case_ids = [101, 205, 101, 303, 205, 404, 101, 505, 303, 606]

# Remove duplicates using set
unique_ids = list(set(test_case_ids))
print(f"Unique IDs: {unique_ids}")

# Sort in ascending order
unique_ids.sort()
print(f"Sorted IDs: {unique_ids}")

# Count occurrences of each ID
id_counts = {}
for test_id in test_case_ids:
    id_counts[test_id] = id_counts.get(test_id, 0) + 1

print(f"ID occurrences: {id_counts}")

# Or using count()
id_counts_v2 = {test_id: test_case_ids.count(test_id) for test_id in unique_ids}
print(f"ID occurrences v2: {id_counts_v2}")
```

### Exercise 5: Log File Analysis

```python
# Analyze application log entries
log_entries = [
    "ERROR: Database connection failed",
    "INFO: User logged in",
    "WARNING: High memory usage",
    "ERROR: API timeout",
    "INFO: Request processed",
    "ERROR: File not found",
    "INFO: Cache cleared"
]

# Task 1: Count each log level
error_count = sum(1 for log in log_entries if "ERROR" in log)
warning_count = sum(1 for log in log_entries if "WARNING" in log)
info_count = sum(1 for log in log_entries if "INFO" in log)

print(f"ERRORS: {error_count}")
print(f"WARNINGS: {warning_count}")
print(f"INFO: {info_count}")

# Task 2: Extract only error messages
errors = [log for log in log_entries if "ERROR" in log]
print(f"\nError logs:")
for error in errors:
    print(f"  - {error}")

# Task 3: Create log level summary
log_summary = {
    "ERROR": error_count,
    "WARNING": warning_count,
    "INFO": info_count
}
print(f"\nLog Summary: {log_summary}")
```

---

## 9. Common Patterns in Testing

### Pattern 1: Validating All Tests Passed

```python
test_results = ["PASS", "PASS", "PASS", "PASS"]

# Method 1: Using all()
all_passed = all(result == "PASS" for result in test_results)
print(f"All tests passed: {all_passed}")

# Method 2: Using loop with break
all_passed = True
for result in test_results:
    if result != "PASS":
        all_passed = False
        break

print(f"All tests passed: {all_passed}")
```

### Pattern 2: Finding Test Coverage Gaps

```python
implemented_tests = {"test_login", "test_signup", "test_profile"}
required_tests = {"test_login", "test_signup", "test_profile", "test_logout", "test_settings"}

# Find missing tests
missing_tests = required_tests - implemented_tests
print(f"Missing tests: {missing_tests}")

# Calculate coverage
coverage = (len(implemented_tests) / len(required_tests)) * 100
print(f"Test coverage: {coverage:.1f}%")
```

### Pattern 3: Grouping Test Results

```python
test_results = [
    {"suite": "login", "test": "valid_creds", "status": "PASS"},
    {"suite": "login", "test": "invalid_creds", "status": "PASS"},
    {"suite": "signup", "test": "new_user", "status": "FAIL"},
    {"suite": "signup", "test": "existing_user", "status": "PASS"},
]

# Group by suite
from collections import defaultdict
suites = defaultdict(list)

for result in test_results:
    suites[result["suite"]].append(result)

for suite, tests in suites.items():
    print(f"\n{suite}:")
    for test in tests:
        print(f"  {test['test']}: {test['status']}")
```

---

## 10. Key Takeaways

✅  **if-elif-else** : Make decisions in code

✅  **for loops** : Iterate over sequences

✅  **while loops** : Repeat while condition is true

✅  **break/continue** : Control loop execution

✅  **Lists** : Ordered, mutable collections - use for test cases, results

✅  **Tuples** : Ordered, immutable - use for fixed configurations

✅  **Sets** : Unordered, unique items - use for removing duplicates

✅  **Dictionaries** : Key-value pairs - use for structured test data

✅  **List comprehensions** : Concise way to create/filter lists

---

## 11. Common Mistakes to Avoid

### Mistake 1: Modifying List While Iterating

```python
# WRONG - Don't modify list while iterating
numbers = [1, 2, 3, 4, 5]
for num in numbers:
    if num % 2 == 0:
        numbers.remove(num)  # Dangerous!

# CORRECT - Create new list or iterate over copy
numbers = [1, 2, 3, 4, 5]
odds = [num for num in numbers if num % 2 != 0]
```

### Mistake 2: Dictionary Key Errors

```python
# WRONG - Accessing non-existent key
person = {"name": "Alice"}
print(person["age"])  # KeyError!

# CORRECT - Use get() with default
print(person.get("age", "N/A"))  # N/A
```

### Mistake 3: Mutable Default Arguments

```python
# WRONG
def add_test(test, results=[]):
    results.append(test)
    return results

# CORRECT
def add_test(test, results=None):
    if results is None:
        results = []
    results.append(test)
    return results
```

---

## 12. Practice Problems

### Problem 1: Grade Multiple Students

Create a program that processes grades for multiple students.

```python
# Input: Dictionary of student grades
students = {
    "Alice": [85, 90, 92],
    "Bob": [78, 82, 88],
    "Charlie": [95, 93, 97]
}

# Calculate and display:
# - Each student's average
# - Highest average
# - Lowest average
# - Overall class average
```

### Problem 2: Shopping Cart

Implement a shopping cart system.

```python
# Features:
# 1. Add items (name, price, quantity)
# 2. Remove items
# 3. Update quantity
# 4. Calculate total
# 5. Apply discount if total > $100 (10% off)
# 6. Display itemized receipt
```

### Problem 3: Temperature Tracker

Track temperatures for a week.

```python
# Tasks:
# - Store daily temperatures (use list)
# - Find highest and lowest temperatures
# - Calculate average temperature
# - Count days above average
# - Find which day had the highest temperature
```

---

**End of Session 2 Notes**

*Next: We'll combine all these concepts with functions and modules in Session 3!*
