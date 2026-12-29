# Raising Exceptions in Python

## What is Raising an Exception?

**Raising an exception** means deliberately generating an error when a particular condition is met.

We use the `raise` keyword to raise an exception manually.

### Syntax

```python
raise ExceptionType("Error message")
```

- `raise` – Used to generate an exception.
- `ExceptionType` – Type of exception to be raised.
- `"Error message"` – Message explaining the error.

# Raising Exceptions and Exception Handling in Python

## 1. Raising an Exception using `raise`

We can use the `raise` keyword to deliberately generate an exception when a particular condition is met.

```python
x = int(input("Enter a positive number: "))

if x < 0:
    raise ValueError("Number cannot be negative")

print("You entered:", x)
```

### Output

**If input is `-5`:**

```text
Enter a positive number: -5
ValueError: Number cannot be negative
```

- `x < 0` evaluates to `True`.
- `raise ValueError` generates an exception.
- Normal execution stops.
- The final `print()` statement is not executed.

**If input is `abc`:**

```text
Enter a positive number: abc
ValueError: invalid literal for int() with base 10: 'abc'
```

- Python cannot convert `"abc"` into an integer.
- Python automatically raises a `ValueError`.
- Normal execution stops.

---

## 2. Using `try-except` to Handle Exceptions

We can use `try-except` to catch and handle exceptions instead of allowing the program to terminate.

```python
try:
    x = int(input("Enter a positive number: "))

    if x < 0:
        raise ValueError("Number cannot be negative")

except ValueError as e:
    print(e)
```

### Output

**If input is `-5`:**

```text
Enter a positive number: -5
Number cannot be negative
```

- `x = -5` is successfully converted into an integer.
- `x < 0` evaluates to `True`.
- `raise ValueError("Number cannot be negative")` generates an exception.
- `except ValueError as e` catches the exception.
- `print(e)` displays the error message.

**If input is `abc`:**

```text
Enter a positive number: abc
invalid literal for int() with base 10: 'abc'
```

- `int(input())` attempts to convert `"abc"` into an integer.
- Python automatically raises a `ValueError`.
- The `if x < 0` statement is never executed.
- `except ValueError as e` catches the exception.
- `print(e)` displays the error message.

**Important:** Both manually raised and automatically raised `ValueError` exceptions can be caught by the same `except ValueError` block.

---

## 3. Using `while True` with `try-except-else`

We can combine a loop with exception handling to repeatedly ask the user for input until a valid positive integer is entered.

```python
while True:
    try:
        x = int(input("Enter a positive number: "))

        if x < 0:
            raise ValueError("Number cannot be negative")

    except ValueError as e:
        print(e)

    else:
        break

print("You entered:", x)
```

### If input is `-5`

```text
Enter a positive number: -5
Number cannot be negative

Enter a positive number:
```

**Execution flow:**

1. `x = -5` (successfully converted into an integer).
2. `x < 0` evaluates to `True`.
3. `raise ValueError("Number cannot be negative")` raises an exception.
4. `except ValueError as e` catches the exception.
5. `print(e)` displays `Number cannot be negative`.
6. `else` is skipped because an exception occurred.
7. The `while` loop repeats and asks for another input.

### If input is `abc`

```text
Enter a positive number: abc
invalid literal for int() with base 10: 'abc'

Enter a positive number:
```

**Execution flow:**

1. `int(input())` attempts to convert `"abc"` into an integer.
2. Python automatically raises a `ValueError`.
3. The `if x < 0` statement is never executed.
4. `except ValueError as e` catches the exception.
5. `print(e)` displays the error message.
6. `else` is skipped.
7. The `while` loop repeats and asks for another input.

### If input is `10`

```text
Enter a positive number: 10
You entered: 10
```

- The input is successfully converted into an integer.
- No exception occurs.
- The `else` block executes.
- `break` terminates the loop.
- The final `print()` statement executes.

---

## 4. Using `except` Without `as e`

We can also handle exceptions without storing the exception object in a variable.

```python
while True:
    try:
        x = int(input("Enter a positive number: "))

        if x < 0:
            raise ValueError("Number cannot be negative")

    except ValueError:
        print("Enter valid positive integer")

    else:
        break
```

**Here:**

- If the user enters a negative number or a non-integer value (such as `abc`), a `ValueError` occurs.
- The `except` block catches the exception.
- `"Enter valid positive integer"` is printed.
- The `else` block is skipped.
- The loop continues and asks for another input.

Unlike `except ValueError as e`, this version does not display the original exception message. It displays our own message instead.

---

## 5. Important Concepts to Remember

| Keyword | Function |
|---|---|
| `try` | Executes code that might generate an exception. |
| `except` | Catches and handles an exception. |
| `as e` | Stores the caught exception object in a variable named `e`. |
| `raise` | Deliberately generates an exception. |
| `else` | Executes only if no exception occurs in the `try` block. |
| `break` | Terminates the loop. |

**Key takeaway:**

- `raise` generates an exception.
- `except` handles the exception.
- `else` executes only when the `try` block completes without an exception.
- Combining `while True` with `try-except-else` allows us to repeatedly request valid input.

## 6. Raising Different Types of Exceptions

We can raise different exceptions depending on the situation.

```python
raise ValueError("Invalid value")
raise TypeError("Invalid type")
raise ZeroDivisionError("Cannot divide by zero")
raise NameError("Name not defined")
```

## 7. Important Points

- `raise` is used to generate exceptions manually.
- We can raise built-in exceptions such as `ValueError` and `TypeError`.
- We can provide our own error message.
- Raised exceptions can be handled using `try-except`.
- If an exception is not handled, it propagates up the call stack and may terminate the program.

### Quick Summary

| Keyword | Purpose |
|---|---|
| `try` | Attempts to execute code. |
| `except` | Handles an exception. |
| `raise` | Generates an exception manually. |
| `return` | Exits the current function. |
