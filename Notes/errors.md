# Exceptions

## 1. Exceptions

An **exception** is an error that occurs while a program is running.

Exceptions can interrupt the normal execution of a program.

### Types of errors

- **Syntax Error:** Occurs when Python code violates its syntax rules.
- **Runtime Error:** Occurs while the program is executing, often because of unexpected input or operations.

Example of a syntax error:

```python
print("Hello, world)
```

The closing quotation mark is missing.

---

## 2. Runtime Errors

Runtime errors occur when something unexpected happens during program execution.

Example:

```python
x = int(input("Enter a number: "))
print(f"x is {x}")
```

If the user enters `cat` instead of a number, Python raises a `ValueError`.

**ValueError:** Occurs when a function receives an argument of the correct type but an inappropriate value.

For example:

```python
int("cat")
```

Python cannot convert `"cat"` into an integer.

**Important:** We should anticipate possible errors and handle them instead of allowing our programs to terminate unexpectedly.

---

## 3. try and except

Python provides `try` and `except` to handle exceptions.

### Syntax

```python
try:
    # Code that might cause an exception

except ErrorType:
    # Code executed if that exception occurs
```

Example:

```python
try:
    x = int(input("Enter a number: "))

except ValueError:
    print("That is not an integer!")
```

**How it works:**

1. Python executes the code inside `try`.
2. If no exception occurs, the `except` block is skipped.
3. If a `ValueError` occurs, Python executes the corresponding `except` block.
4. The program can continue executing after handling the exception.

### Important: Keep try blocks small

Only include the statements that might cause the expected exception inside `try`.

For example:

```python
try:
    x = int(input("Enter a number: "))

except ValueError:
    print("Invalid input!")

else:
    print(f"x is {x}")
```

This keeps the error-handling section focused.

---

## 4. else

The `else` block is executed only when the `try` block completes without raising an exception.

### Syntax

```python
try:
    # Statements that might cause an exception

except ValueError:
    # Executes if ValueError occurs

else:
    # Executes if no exception occurs
```

Example:

```python
try:
    x = int(input("Enter a number: "))

except ValueError:
    print("Invalid input!")

else:
    print(f"x is {x}")
```

**Remember:**

- `try` – Attempts to execute the code.
- `except` – Handles a specified exception.
- `else` – Executes when no exception occurs in `try`.

### Using while with try and except

We can repeatedly ask the user for input until valid input is received.

```python
while True:
    try:
        x = int(input("Enter a number: "))

    except ValueError:
        print("Invalid input!")

    else:
        break

print(f"x is {x}")
```

**Explanation:**

1. `while True` creates an infinite loop.
2. Python attempts to convert the input into an integer.
3. If a `ValueError` occurs, the error message is printed and the loop repeats.
4. If the input is valid, the `else` block executes.
5. `break` terminates the loop.
6. The program prints the valid value of `x`.

---

## 5. Creating a Function to Get an Integer

Instead of repeatedly writing the same input-validation code, we can create a reusable function.

### First approach – Using break

```python
def get_int():
    while True:
        try:
            x = int(input("Enter a number: "))

        except ValueError:
            print("Invalid input!")

        else:
            break

    return x
```

### Second approach – Using return

We can simplify the previous function by using `return` instead of `break`.

```python
def get_int():
    while True:
        try:
            x = int(input("Enter a number: "))

        except ValueError:
            print("Invalid input!")

        else:
            return x
```

**Why use return instead of break?**

- `break` terminates the loop but allows the function to continue executing.
- `return` immediately terminates the function and sends a value back to the caller.

The important thing is that return terminates the entire function, not just the loop.

### Third approach – Shorter implementation

We can simplify the function further:

```python
def get_int():
    while True:
        try:
            return int(input("Enter a number: "))

        except ValueError:
            print("Invalid input!")
```

Here, if the input is valid, `return` sends the integer back immediately.

If a `ValueError` occurs, the `except` block executes and the loop repeats.

---

## 6. pass

`pass` is a statement that does nothing.

It can be used when we want Python to handle an exception without displaying an error message.

Example:

```python
def get_int():
    while True:
        try:
            return int(input("Enter a number: "))

        except ValueError:
            pass
```

**How it works:**

- If valid input is received, the function returns the integer.
- If invalid input is received, `pass` does nothing.
- The loop repeats and asks the user for input again.

### Important

`pass` does not terminate a loop or skip the next iteration by itself. It simply does nothing.

---

## 7. Passing Arguments to get_int()

We can make our function more flexible by allowing the user to specify the input prompt.

```python
def get_int(prompt):
    while True:
        try:
            return int(input(prompt))

        except ValueError:
            pass


def main():
    x = get_int("What's x? ")
    print(f"x is {x}")


main()
```

**Explanation:**

- `prompt` is a parameter of the function.
- `"What's x? "` is the argument passed to the function.
- `input(prompt)` displays the supplied prompt.
- The function keeps requesting input until a valid integer is received.

This makes `get_int()` reusable with different prompts.

For example:

```python
age = get_int("Enter your age: ")
number = get_int("Enter a number: ")
```

---

## 8. Quick Revision

| Concept | Meaning |
|---|---|
| Exception | An error occurring during program execution |
| SyntaxError | Code violates Python syntax |
| ValueError | An inappropriate value is supplied |
| try | Attempts to execute potentially problematic code |
| except | Handles a specified exception |
| else | Executes if no exception occurs in `try` |
| break | Terminates the nearest loop |
| return | Terminates a function and optionally returns a value |
| pass | Does nothing; acts as a placeholder |

### Important differences

**break vs return vs pass**

- `break` → Exits a loop.
- `return` → Exits a function.
- `pass` → Does nothing.

**try-except-else**

- `try` → Attempt the operation.
- `except` → Handle an exception.
- `else` → Execute if the operation succeeds.

# Debugger (`pdb`)

A **Debugger** is a tool that helps us investigate a program while it is running. It allows us to understand how the program executes and identify where something goes wrong.

### What can a debugger do?
- Execute a program one line at a time.
- Check the values stored in variables.
- Identify where something goes wrong.
- Understand the flow of program execution.
- Help us find and fix bugs.

### Python Debugging Tool – `pdb`

Python has a built-in debugging tool called **`pdb` (Python Debugger)**.

We can use it to pause program execution and examine what is happening inside the program.

```python
import pdb

x = 10
y = 5

pdb.set_trace()  # Execution pauses here

result = x + y
print(result)
```

### Important `pdb` Commands

| Command | Function |
|---|---|
| `n` (next) | Execute the next line |
| `s` (step) | Step into a function |
| `c` (continue) | Continue execution until the next breakpoint |
| `p variable` | Print the value of a variable |
| `q` (quit) | Quit the debugger |
| `l` (list) | Display surrounding lines of code |

### Debugging in VS Code

VS Code also provides a graphical debugger (GUI).

It allows us to:
- Set breakpoints at specific lines.
- Execute code step by step.
- Inspect variable values.
- Follow the execution flow.

### Important Note

**Debugging is not just about fixing errors. It is about understanding why a program isn't behaving as expected.**

---

## Reference

- [CS50P – Lecture 3: Exceptions](https://cs50.harvard.edu/python/notes/3/)
- [Python Documentation – Errors and Exceptions](https://docs.python.org/3/tutorial/errors.html)
