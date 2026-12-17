# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
```
class Demo:
    # Constructor
    def __init__(self):
        self.status = "Alive"
        print(self.status)

    # Destructor
    def __del__(self):
        print("Object is being destroyed")


# Create an instance of Demo
d = Demo()

# Delete the object explicitly
del d
```

## 🧪 Output
<img width="284" height="61" alt="image" src="https://github.com/user-attachments/assets/3e6acc2d-a2d2-415b-bd6c-bafc77d11378" />


## Result
Successfully wrote a project demonstrates how to implement a **destructor** in Python using a simple class.

