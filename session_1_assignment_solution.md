# Session 1 Assignment - Solution Guide (For Instructor)

## Grade Calculator - Complete Solution

```python
# grade_calculator.py
# Assignment Solution for Session 1

print("=" * 40)
print("     GRADE CALCULATOR     ")
print("=" * 40)
print()

# Function to validate score input
def get_valid_score(prompt):
    """Get a valid score between 0 and 100"""
    while True:
        try:
            score = float(input(prompt))
            if 0 <= score <= 100:
                return score
            else:
                print("Error: Score must be between 0 and 100. Please try again.")
        except ValueError:
            print("Error: Please enter a valid number.")

# Get input from user with validation
print("Please enter all scores (0-100):")
assignment_score = get_valid_score("Enter Assignment Score: ")
midterm_score = get_valid_score("Enter Mid-term Score: ")
final_score = get_valid_score("Enter Final Exam Score: ")
participation_score = get_valid_score("Enter Participation Score: ")

# Define weights
assignment_weight = 0.30
midterm_weight = 0.25
final_weight = 0.35
participation_weight = 0.10

# Calculate weighted final grade
final_grade = (
    (assignment_score * assignment_weight) +
    (midterm_score * midterm_weight) +
    (final_score * final_weight) +
    (participation_score * participation_weight)
)

# Determine letter grade
if final_grade >= 90:
    letter_grade = "A"
elif final_grade >= 80:
    letter_grade = "B"
elif final_grade >= 70:
    letter_grade = "C"
elif final_grade >= 60:
    letter_grade = "D"
else:
    letter_grade = "F"

# Determine pass/fail status
status = "PASSED" if final_grade >= 60 else "FAILED"

# Display results
print("\n" + "-" * 40)
print("     RESULTS     ")
print("-" * 40)

print(f"Assignment: {assignment_score:.2f} (Weight: {assignment_weight*100:.0f}%)")
print(f"Mid-term: {midterm_score:.2f} (Weight: {midterm_weight*100:.0f}%)")
print(f"Final Exam: {final_score:.2f} (Weight: {final_weight*100:.0f}%)")
print(f"Participation: {participation_score:.2f} (Weight: {participation_weight*100:.0f}%)")

print(f"\nFinal Grade: {final_grade:.2f}")
print(f"Letter Grade: {letter_grade}")
print(f"\nStatus: {status}")

# Bonus 1: Dean's List check
if final_grade >= 85:
    print("\n🌟 Congratulations! You made the Dean's List! 🌟")

# Bonus 2: Points needed for next grade
print("\n" + "-" * 40)
if letter_grade == "F":
    points_needed = 60 - final_grade
    print(f"Points needed for D: {points_needed:.2f}")
elif letter_grade == "D":
    points_needed = 70 - final_grade
    print(f"Points needed for C: {points_needed:.2f}")
elif letter_grade == "C":
    points_needed = 80 - final_grade
    print(f"Points needed for B: {points_needed:.2f}")
elif letter_grade == "B":
    points_needed = 90 - final_grade
    print(f"Points needed for A: {points_needed:.2f}")
else:
    print("Perfect! You have the highest grade!")

print("=" * 40)
```

---

## Alternative Solution (Simpler Version for Beginners)

```python
# grade_calculator_simple.py
# Simplified version without functions

print("===== Grade Calculator =====\n")

# Get input
assignment = float(input("Enter Assignment Score (0-100): "))
midterm = float(input("Enter Mid-term Score (0-100): "))
final = float(input("Enter Final Exam Score (0-100): "))
participation = float(input("Enter Participation Score (0-100): "))

# Check if all scores are valid
if (assignment < 0 or assignment > 100 or
    midterm < 0 or midterm > 100 or
    final < 0 or final > 100 or
    participation < 0 or participation > 100):
    print("\nError: All scores must be between 0 and 100!")
else:
    # Calculate weighted grade
    final_grade = (assignment * 0.30 + 
                   midterm * 0.25 + 
                   final * 0.35 + 
                   participation * 0.10)
  
    # Determine letter grade
    if final_grade >= 90:
        letter = "A"
    elif final_grade >= 80:
        letter = "B"
    elif final_grade >= 70:
        letter = "C"
    elif final_grade >= 60:
        letter = "D"
    else:
        letter = "F"
  
    # Display results
    print("\n----- Results -----")
    print(f"Assignment: {assignment} (Weight: 30%)")
    print(f"Mid-term: {midterm} (Weight: 25%)")
    print(f"Final Exam: {final} (Weight: 35%)")
    print(f"Participation: {participation} (Weight: 10%)")
    print(f"\nFinal Grade: {final_grade:.2f}")
    print(f"Letter Grade: {letter}")
  
    if final_grade >= 60:
        print("\nStatus: PASSED")
    else:
        print("\nStatus: FAILED")
  
    # Bonus: Dean's List
    if final_grade >= 85:
        print("\n🌟 Dean's List! 🌟")
```

---

## Evaluation Rubric

### Points Distribution (Total: 100 points)

**1. Input Handling (20 points)**

* Getting all 4 scores: 10 points
* Proper variable naming: 5 points
* Type conversion (float): 5 points

**2. Calculation Logic (30 points)**

* Correct weight application: 20 points
* Accurate final grade calculation: 10 points

**3. Letter Grade Assignment (20 points)**

* Correct conditional logic: 15 points
* All grade ranges covered: 5 points

**4. Output Display (20 points)**

* All required information displayed: 10 points
* Proper formatting (2 decimal places): 5 points
* Clear and readable output: 5 points

**5. Input Validation (10 points - Bonus)**

* Validates score range (0-100): 10 points

**Extra Credit:**

* Dean's List feature: +5 points
* Points to next grade: +5 points
* Exceptional formatting/UX: +5 points

---

## Common Mistakes to Watch For

### Mistake 1: Incorrect Weight Calculation

```python
# WRONG
final_grade = assignment * 30  # This multiplies by 30, not 30%

# CORRECT
final_grade = assignment * 0.30  # This multiplies by 30%
```

### Mistake 2: Integer Division Issues

```python
# WRONG (in older Python 2 style)
final_grade = assignment * 30 / 100  # Could cause issues

# CORRECT
final_grade = assignment * 0.30
```

### Mistake 3: Missing Input Validation

```python
# Students might forget to check:
if score < 0 or score > 100:
    print("Invalid score!")
```

### Mistake 4: Comparison Logic Errors

```python
# WRONG - Order matters!
if grade >= 60:
    letter = "D"
elif grade >= 70:
    letter = "C"
# This will never reach C because 70 is also >= 60

# CORRECT - Start from highest
if grade >= 90:
    letter = "A"
elif grade >= 80:
    letter = "B"
```

### Mistake 5: String Concatenation with Numbers

```python
# WRONG
print("Grade: " + final_grade)  # Error

# CORRECT
print(f"Grade: {final_grade}")
# OR
print("Grade: " + str(final_grade))
```

---

## Testing the Assignment

### Test Cases

**Test Case 1: Perfect Score**

* Input: 100, 100, 100, 100
* Expected: Final Grade = 100.00, Letter Grade = A, PASSED

**Test Case 2: Borderline A**

* Input: 90, 90, 90, 90
* Expected: Final Grade = 90.00, Letter Grade = A, PASSED

**Test Case 3: Mid-Range**

* Input: 85, 78, 92, 88
* Expected: Final Grade = 86.15, Letter Grade = B, PASSED

**Test Case 4: Failing**

* Input: 50, 55, 58, 60
* Expected: Final Grade = 55.55, Letter Grade = F, FAILED

**Test Case 5: Edge Cases**

* Input: 0, 0, 0, 0
* Expected: Final Grade = 0.00, Letter Grade = F, FAILED

**Test Case 6: Invalid Input (for bonus)**

* Input: 101, 50, 50, 50
* Expected: Error message about invalid score

---

## Discussion Points for Review Session

1. **Why use float instead of int for scores?**
   * Allows decimal scores like 87.5
   * More accurate calculations
2. **Why multiply by 0.30 instead of 30?**
   * 30% = 30/100 = 0.30
   * Direct multiplication is more efficient
3. **Why check highest grade first in if-elif?**
   * Once a condition is true, rest are skipped
   * Prevents lower grades from being assigned incorrectly
4. **How would this scale for more assignments?**
   * Lead into Session 2 topics (lists, loops)
   * Could store multiple assignment scores
5. **Real-world applications in testing:**
   * Test score analysis
   * Performance metrics calculation
   * Pass/fail criteria evaluation

---

## Extension Ideas for Advanced Students

1. **Multiple Students:**
   * Allow calculating grades for multiple students
   * Store results and compare
2. **Grade Curve:**
   * Add bonus points to all scores
   * Adjust passing threshold
3. **Save to File:**
   * Write results to a text file
   * Read previous grades
4. **Visual Representation:**
   * Use ASCII art to show grade distribution
   * Create simple bar chart with symbols

---

**End of Solution Guide**
