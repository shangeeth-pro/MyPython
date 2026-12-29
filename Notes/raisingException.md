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

# Exception Handling – `raise`, `try`, `except` and `else`

## 1. Raising an Exception using `raise`

We can manually raise an exception using the `raise` keyword.

```python
x = int(input("Enter a positive number: "))

if x < 0:
    raise ValueError("Number cannot be negative")

print("You entered:", x)
```

### Case 1: Entering a negative number

**Input:**
```text
Enter a positive number: -3
```

**Output:**
```text
Traceback (most recent call last):
  File "Test30.py", line 4, in <module>
    raise ValueError("Number cannot be negative")
ValueError: Number cannot be negative
```

- `raise` manually raises a `ValueError` exception.
- Since the exception is not handled, Python displays the traceback.
- The custom error message is displayed along with the exception type.

### Case 2: Entering a non-integer value

**Input:**
```text
Enter a positive number: abc
```

**Output:**
```text
Traceback (most recent call last):
  File "Test30.py", line 1, in <module>
    x = int(input("Enter a positive number: "))
ValueError: invalid literal for int() with base 10: 'abc'
```

- Here, the exception occurs at `int()`.
- Python automatically raises a `ValueError` because `'abc'` cannot be converted into an integer.
- Again, since the exception is not handled, Python displays the traceback.

**Important:** Exceptions can be raised manually using `raise` or automatically by Python when an operation encounters an error.

---

## 2. Handling Exceptions using `try-except`

We can handle exceptions using `try-except` to prevent Python from displaying an unhandled exception traceback.

```python
try:
    x = int(input("Enter a positive number: "))

    if x < 0:
        raise ValueError("Number cannot be negative")

    print("You entered:", x)

except ValueError as e:
    print(e)
```

### Case 1: Entering a negative number

**Input:**
```text
Enter a positive number: -3
```

**Output:**
```text
Number cannot be negative
```

### Case 2: Entering a non-integer value

**Input:**
```text
Enter a positive number: abc
```

**Output:**
```text
invalid literal for int() with base 10: 'abc'
```

- `except ValueError as e` catches the `ValueError` exception.
- `e` stores the exception message.
- `print(e)` displays the message without the traceback.

**Important:** Both manually raised and automatically raised `ValueError` exceptions can be caught by the same `except` block.

---

## 3. Using `while`, `try-except` and `else`

We can combine these concepts to repeatedly ask the user for input until a valid positive integer is entered.

```python
while True:
    try:
        x = int(input("Enter a positive number: "))

        if x < 0:
            raise ValueError

    except ValueError:
        print("Enter valid positive integer")

    else:
        break
```

### Case 1: Entering a negative number

**Output:**
```text
Enter a positive number: -3
Enter valid positive integer
Enter a positive number:
```

### Case 2: Entering a non-integer value

**Output:**
```text
Enter a positive number: abc
Enter valid positive integer
Enter a positive number:
```

### How does it work?

1. `while True` creates an infinite loop.
2. The `try` block attempts to convert the input into an integer.
3. If the input is negative, `raise ValueError` manually raises an exception.
4. If an exception occurs, the `except` block catches it and prints the error message.
5. After handling the exception, the loop starts again.
6. If no exception occurs, the `else` block is executed.
7. `break` terminates the loop.

### Important: The `else` block in exception handling

The `else` block executes **only when the `try` block completes without raising an exception**.

| Situation | Executed block |
|---|---|
| No exception occurs | `else` |
| An exception occurs | `except` |

In this example, `break` is placed inside `else` because we want to terminate the loop only when the input is valid.

**Note:** To accept strictly positive integers, change `if x < 0` to `if x <= 0`, since zero is neither positive nor negative.
