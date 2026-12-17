# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
```
# Base class 1
class Calculation1:
    def Summation(self, a, b):
        return a + b


# Base class 2
class Calculation2:
    def Subtraction(self, a, b):
        return a - b


# Derived class (inherits from both)
class Derived(Calculation1, Calculation2):
    def Division(self, a, b):
        if b == 0:
            return "Cannot divide by zero"
        return a / b


# Get user input
a = float(input("Enter first number: "))
b = float(input("Enter second number: "))

# Create an object of the Derived class
obj = Derived()

# Display results
print("\n--- Results ---")
print("Sum        :", obj.Summation(a, b))
print("Difference :", obj.Subtraction(a, b))
print("Division   :", obj.Division(a, b))
```
## Output
<img width="286" height="184" alt="image" src="https://github.com/user-attachments/assets/8d87552c-4cd5-4a49-aed5-1bc8daf5a1ba" />

## Result
Successfully wrote a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.
