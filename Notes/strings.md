# Python Strings

## 1. Introduction to Strings

A **string** is a sequence of characters enclosed within single quotes (`' '`), double quotes (`" "`), or triple quotes (`''' '''`).

```python
name = "Shangeeth"
message = 'Hello, World!'
```

Strings are:

- **Ordered:** Each character has a specific position (index).
- **Immutable:** Once created, individual characters cannot be changed.
- **Iterable:** We can access each character using a loop.

---

## 2. String Indexing

Each character in a string has an index.

**Important:** Indexing starts from `0`.

```python
name = "Python"

print(name[0])  # P
print(name[1])  # y
print(name[3])  # h
print(name[5])  # n
```

### Negative Indexing

Negative indexing allows us to access characters from the end.

- `-1` → Last character
- `-2` → Second-last character
- `-3` → Third-last character

```python
name = "Python"

print(name[-1])  # n
print(name[-2])  # o
print(name[-3])  # h
```

---

## 3. String Slicing

Slicing allows us to extract a portion of a string.

### Syntax

```python
string[start:end]
```

- `start` – Index where slicing begins (included).
- `end` – Index where slicing stops (excluded).

Example:

```python
phone = "617-495-1000"

print(phone[0:3])   # 617
print(phone[4:7])   # 495
print(phone[8:12])  # 1000
```

### Omitting start and end

If `start` is omitted, slicing begins from the first character.

If `end` is omitted, slicing continues until the end.

```python
phone = "617-495-1000"

print(phone[:3])   # 617
print(phone[8:])   # 1000
print(phone[:])    # 617-495-1000
```

**Remember:** The ending index is always excluded.

---

## 4. String Methods

Python provides several built-in string methods to manipulate strings.

### capitalize()

Capitalizes the first character and converts the remaining characters to lowercase.

```python
x = "hello WORLD"

print(x.capitalize())
# Hello world
```

### title()

Capitalizes the first character of each word and converts the remaining characters of each word to lowercase.

```python
x = "hello world"

print(x.title())
# Hello World
```

### strip()

Removes whitespace from both the beginning and the end of a string.

```python
x = "   Hello World   "

print(x.strip())
# Hello World
```

**Important:** `strip()` does not remove spaces between words.

### lstrip() and rstrip()

- `lstrip()` removes whitespace from the left side.
- `rstrip()` removes whitespace from the right side.

```python
x = "   Hello World   "

print(x.lstrip())
# Hello World   

print(x.rstrip())
#    Hello World
```

### Combining string methods

We can combine multiple string methods.

```python
x = "   nagulan shangeeth   "

print(x.strip().title())
# Nagulan Shangeeth
```

Here:

1. `strip()` removes whitespace from both ends.
2. `title()` capitalizes the first character of each word.

**Useful observation:** `strip().title()` can be useful when handling user input with unwanted spaces and inconsistent capitalization.

However, remember that `title()` changes the capitalization of the remaining characters too.

---

## 5. join()

`join()` combines multiple strings into one string using a specified separator.

### Syntax

```python
separator.join(iterable)
```

Example:

```python
list1 = ['hello', 'hi', 'world']

x = ', '.join(list1)
y = ' '.join(list1)

print(x)
# hello, hi, world

print(y)
# hello hi world
```

**Explanation:**

- `', '.join(list1)` combines the elements using comma and space.
- `' '.join(list1)` combines the elements using a space.

Another example:

```python
words = ["Python", "is", "interesting"]

sentence = "-".join(words)

print(sentence)
# Python-is-interesting
```

**Important:** `join()` is called on the separator string, not on the list.

---

## 6. Other Useful String Methods

### lower()

Converts all characters to lowercase.

```python
x = "HELLO WORLD"

print(x.lower())
# hello world
```

### upper()

Converts all characters to uppercase.

```python
x = "hello world"

print(x.upper())
# HELLO WORLD
```

### swapcase()

Converts uppercase characters to lowercase and lowercase characters to uppercase.

```python
x = "Hello WORLD"

print(x.swapcase())
# hELLO world
```

### find()

Returns the index of the first occurrence of a specified substring.

```python
x = "Hello World"

print(x.find("World"))
# 6

print(x.find("Python"))
# -1
```

If the substring is not found, `find()` returns `-1`.

### count()

Returns the number of occurrences of a specified substring.

```python
x = "banana"

print(x.count("a"))
# 3
```

### replace()

Replaces a specified substring with another string.

```python
x = "I like Java"

y = x.replace("Java", "Python")

print(y)
# I like Python
```

The original string remains unchanged.

---

## 7. String Immutability

Strings are immutable, meaning we cannot directly change individual characters after creating a string.

Example:

```python
x = "Hello"

x[0] = "Y"  # TypeError
```

Instead, we can create a new string.

```python
x = "Hello"

x = "Y" + x[1:]

print(x)
# Yello
```

Here, a new string is created and assigned to `x`.

**Remember:** String methods do not modify the original string. They return a new string.

---

## 8. Formatted Strings (f-strings)

An **f-string** allows us to insert variable values directly inside a string using curly braces `{}`.

### Basic example

```python
name = "Steve"
age = 20

print(f"My name is {name} and I am {age} years old.")
```

Output:

```text
My name is Steve and I am 20 years old.
```

Here:

- `f` before the quotation mark indicates a formatted string.
- Variables are placed inside `{}`.
- Python replaces the variables with their corresponding values.

### Multiple-line f-strings

We can use triple quotes to create strings across multiple lines.

```python
name = "Steve"
age = 20

print(f'''My name is {name}.
I am {age} years old.
I am learning Python.''')
```

Output:

```text
My name is Steve.
I am 20 years old.
I am learning Python.
```

**Note:** Triple quotes (`''' '''` or `""" """`) allow us to write multiline strings.

### Using f-strings inside functions

```python
def introduce(name, age):
    return f"My name is {name} and I am {age} years old."

result = introduce("Steve", 20)

print(result)
```

Output:

```text
My name is Steve and I am 20 years old.
```

We can also return a multiline f-string.

```python
def introduce(name, age):
    return f'''My name is {name}.
I am {age} years old.
I am learning Python.'''

result = introduce("Steve", 20)

print(result)
```

Output:

```text
My name is Steve.
I am 20 years old.
I am learning Python.
```

---

## 9. Iterating Through Strings

Since strings are iterable, we can use a `for` loop to access each character.

```python
word = "Python"

for i in word:
    print(i)
```

Output:

```text
P
y
t
h
o
n
```

We can also iterate using indexes.

```python
word = "Python"

for i in range(len(word)):
    print(word[i])
```

- `len(word)` returns the number of characters.
- `range(len(word))` generates the indexes.
- `word[i]` accesses each character.

---

## 10. Useful String Operations

### len()

Returns the number of characters in a string, including spaces.

```python
x = "Hello World"

print(len(x))
# 11
```

### in operator

Checks whether a substring exists in a string.

```python
x = "Hello World"

print("Hello" in x)
# True

print("Python" in x)
# False
```

### Concatenation (+)

Combines two or more strings.

```python
x = "Hello"
y = "World"

z = x + " " + y

print(z)
# Hello World
```

### Repetition (*)

Repeats a string a specified number of times.

```python
x = "Hi "

print(x * 3)
# Hi Hi Hi
```

---

## 11. Important Observations

1. String indexing starts from `0`.
2. Negative indexing starts from `-1`.
3. The ending index in slicing is excluded.
4. Strings are immutable.
5. String methods return new strings rather than modifying the original.
6. `strip()` removes whitespace from both ends, not between words.
7. `capitalize()` capitalizes only the first character and converts the rest to lowercase.
8. `title()` capitalizes the beginning of each word.
9. `join()` combines strings using a specified separator.
10. `find()` returns `-1` when the specified substring is not found.
11. `len()` counts spaces and other characters too.
12. Triple quotes allow multiline strings.

---

## 12. Quick Revision

| Method / Operation | Description |
|---|---|
| `x.capitalize()` | Capitalizes the first character |
| `x.title()` | Capitalizes the beginning of each word |
| `x.strip()` | Removes whitespace from both ends |
| `x.lstrip()` | Removes whitespace from the left |
| `x.rstrip()` | Removes whitespace from the right |
| `separator.join(x)` | Joins strings using a separator |
| `x.lower()` | Converts to lowercase |
| `x.upper()` | Converts to uppercase |
| `x.swapcase()` | Reverses letter case |
| `x.find(a)` | Finds the first occurrence of `a` |
| `x.count(a)` | Counts occurrences of `a` |
| `x.replace(a, b)` | Replaces `a` with `b` |
| `len(x)` | Returns the number of characters |
| `a in x` | Checks whether `a` exists in `x` |
| `x[a:b]` | Extracts a portion of a string |
| `x + y` | Combines strings |
| `x * n` | Repeats a string `n` times |

---

## Reference

- [CS50P – Python Notes](https://cs50.harvard.edu/python/notes/)
- [Python Documentation – Text Sequence Type (str)](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)
