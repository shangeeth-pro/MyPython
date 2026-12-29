# Raising Exceptions in Python

## 1. What is Raising an Exception?

**Raising an exception** means deliberately generating an error when a particular condition is met.

We use the `raise` keyword to raise an exception manually.

### Syntax

```python
raise ExceptionType("Error message")
```

- `raise` – Used to generate an exception.
- `ExceptionType` – Type of exception to be raised.
- `"Error message"` – Message explaining the error.

## 2. Example – Raising a ValueError

```python
x = int(input("Enter a positive number: "))

if x < 0:
    raise ValueError("Number cannot be negative")

print("You entered:", x)
```

If the user enters a negative number, Python raises a `ValueError` and stops normal execution unless the exception is handled.

## 3. Raising an Exception with try-except

We can raise an exception and handle it using `try-except`.

```python
try:
    x = int(input("Enter a positive number: "))

    if x < 0:
        raise ValueError("Number cannot be negative")

except ValueError as e:
    print(e)
```

**Output (if input is -5):**

```text
Number cannot be negative
```

- `raise` – Generates the exception.
- `except` – Catches and handles the exception.
- `as e` – Stores the exception object in variable `e`.
- `print(e)` – Displays the error message.

## 4. Raising Different Types of Exceptions

We can raise different exceptions depending on the situation.

```python
raise ValueError("Invalid value")
raise TypeError("Invalid type")
raise ZeroDivisionError("Cannot divide by zero")
raise NameError("Name not defined")
```

## 5. Difference Between raise and except

| `raise` | `except` |
|---|---|
| Generates an exception manually. | Catches an exception. |
| Signals that something has gone wrong. | Defines what to do when an exception occurs. |

## 6. Important Points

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
