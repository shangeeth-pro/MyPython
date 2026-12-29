# Errors and Exception Handling in Python

## 1. Types of Errors

Errors in Python can broadly be classified into three categories.

### 1. Syntax Errors
Occur when Python's grammar rules are violated.

```python
if x > 5
    print("Hello")
```
**Error:** Missing `:` after the `if` condition.

### 2. Exceptions (Runtime Errors)
Occur while the program is executing.

Some common exceptions:

| Exception | When does it occur? |
|---|---|
| `NameError` | When using a variable that hasn't been defined. |
| `TypeError` | When an operation is performed on an inappropriate data type. |
| `ValueError` | When a function receives the correct data type but an inappropriate value. |
| `IndexError` | When accessing an index that doesn't exist in a list or tuple. |
| `KeyError` | When accessing a dictionary key that doesn't exist. |
| `ZeroDivisionError` | When dividing a number by zero. |
| `AttributeError` | When accessing an attribute or method that an object doesn't have. |
| `FileNotFoundError` | When the specified file cannot be found. |
| `ModuleNotFoundError` | When Python cannot find the requested module. |
| `ImportError` | When an import operation fails. |
| `RecursionError` | When the maximum recursion depth is exceeded. |
| `OverflowError` | When a numerical operation produces a result too large to represent. |

### 3. Logical Errors
Occur when the program executes without raising an error but produces an incorrect result.

Example:

```python
x = 10
y = 5

result = x - y  # Intended to calculate the sum
print(result)
```

Output: `5`

The program runs successfully, but the intended operation was addition.

---

## 2. Exception Handling – `try` and `except`

Exception handling allows us to handle runtime errors without abruptly terminating the program.

### Basic Syntax

```python
try:
    # Code that might produce an error

except ErrorType:
    # Code to handle the error
```

- `try` – Executes code that might produce an error.
- `except` – Executes when the corresponding exception occurs.

### Example 1: Handling ValueError

```python
try:
    x = int(input("Enter a number: "))
    print(x)

except ValueError:
    print("Please enter a valid integer.")
```

If the user enters a value that cannot be converted into an integer, a `ValueError` occurs.

### Example 2: Handling Multiple Exceptions

We can use multiple `except` blocks to handle different types of errors separately.

```python
try:
    x = int(input("Enter a number: "))
    result = 100 / x
    print(result)

except ValueError:
    print("Please enter a valid integer.")

except ZeroDivisionError:
    print("Cannot divide by zero.")
```

- `ValueError` – When the input cannot be converted into an integer.
- `ZeroDivisionError` – When the user enters zero.

### Example 3: Handling Multiple Exceptions in One Block

We can also handle multiple exception types using a single `except` block.

```python
try:
    x = int(input("Enter a number: "))
    print(100 / x)

except (ValueError, ZeroDivisionError):
    print("Something went wrong!")
```

### Example 4: General Exception Handling

We can use `Exception` to handle most ordinary runtime exceptions.

```python
try:
    x = int(input("Enter a number: "))
    print(100 / x)

except Exception:
    print("An error occurred!")
```

**Note:** Handling specific exceptions is generally better because it allows us to provide appropriate messages for different errors.

---

## 3. The `return` Statement in Exception Handling

The `return` statement immediately exits the function.

```python
def main():
    try:
        x = int(input("Enter a number: "))

    except ValueError:
        print("Invalid input")
        return

    print("You entered:", x)

main()
```

If a `ValueError` occurs:
1. The `except` block executes.
2. The error message is printed.
3. `return` exits the function.
4. The remaining statements inside the function are not executed.

---
## Example
```python
distances = {
    "Voyager 1": "163.0",
    "Voyager 2": "136.0",
    "Pioneer 10": "140.0",
    "New Horizons": "unknown"
}


def main():
    spacecraft = input("Enter a spacecraft: ")

    try:
        au = float(distances[spacecraft])

    except KeyError:
        print(f"'{spacecraft}' is not in dictionary")
        return

    except ValueError:
        print(f"Can't convert '{distances[spacecraft]}' to a float")
        return

    print(f"{spacecraft} is {au} AU from Earth")


main()
```
- except KeyError: Handles errors caused by missing dictionary keys.
- except ValueError: Handles errors caused by inappropriate values.
- return: Immediately exits the function(main)

## 4. Important Points to Remember

- We can use `try-except` to handle different types of exceptions.
- Multiple `except` blocks can be used with a single `try` block.
- Python executes the first matching `except` block.
- Multiple exception types can be handled in one `except` block using parentheses.
- `Exception` is a general parent class for most common runtime exceptions.
- Logical errors are not automatically caught by `try-except`.
- `return` immediately exits the function.

### Quick Summary

| Keyword | Purpose |
|---|---|
| `try` | Attempts to execute code. |
| `except` | Handles an exception. |
| `return` | Exits the current function. |
| `Exception` | General parent class for most ordinary exceptions. |
