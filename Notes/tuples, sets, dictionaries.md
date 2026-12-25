# Tuples, Sets and Dictionaries in Python

All three are collection data types in Python. They can store multiple values, including values of different data types.

## 1. Difference between List, Tuple and Set

List, tuple and set are collection data types in Python, but they differ in mutability, syntax, ordering and allowed values.

| Feature | List | Tuple | Set |
|---|---|---|---|
| Mutability | Mutable | Immutable | Mutable |
| Ordering | Ordered | Ordered | Unordered |
| Duplicate values | Allowed | Allowed | Not allowed |
| Syntax | Square brackets `[]` | Parentheses `()` | Curly braces `{}` |
| Example | `[1, 2, 3]` | `(1, 2, 3)` | `{1, 2, 3}` |

**Important:** All three can store values of different data types.

---

# 2. Tuples

A tuple is an ordered collection of elements that cannot be changed after it is created.

### Key points

- Immutable (cannot be modified after creation).
- Ordered (maintains the position of elements).
- Allows duplicate values.
- Can store different data types.
- Uses parentheses `()`.

### Example

```python
student = ("Steve", 20, "Computer Science")

print(student)
print(student[0])
print(student[1])
```

Output:

```text
('Steve', 20, 'Computer Science')
Steve
20
```

### Accessing elements

Like lists, tuple elements can be accessed using indexes.

```python
numbers = (10, 20, 30, 40)

print(numbers[0])  # 10
print(numbers[2])  # 30
print(numbers[-1]) # 40
```

### Slicing a tuple

```python
numbers = (10, 20, 30, 40, 50)

print(numbers[1:4])
# (20, 30, 40)
```

### Immutability

We cannot change, add or remove individual elements of a tuple after creating it.

```python
numbers = (10, 20, 30)

numbers[0] = 100
# TypeError
```

### Tuple with a single element

A tuple containing only one element must have a comma.

```python
x = (10)
y = (10,)

print(type(x))  # int
print(type(y))  # tuple
```

Without the comma, Python treats `(10)` as an ordinary integer expression.

### Tuple methods

Since tuples are immutable, they have fewer methods than lists.

| Method | Purpose |
|---|---|
| `count()` | Counts how many times a value appears |
| `index()` | Returns the index of a value |

Example:

```python
numbers = (10, 20, 10, 30, 10)

print(numbers.count(10)) # 3
print(numbers.index(20)) # 1
```

---

# 3. Sets

A set is an unordered collection of unique elements.

### Key points

- Mutable (can be modified).
- Unordered (does not maintain a fixed position for elements).
- Does not allow duplicate values.
- Can store different data types.
- Uses curly braces `{}`.

### Example

```python
numbers = {1, 2, 3, 4, 5}

print(numbers)
```

### Duplicate values

Sets automatically remove duplicate values.

```python
numbers = {1, 2, 2, 3, 3, 4}

print(numbers)
# {1, 2, 3, 4}
```

### Adding elements

We can use `add()` to add a single element to a set.

```python
numbers = {1, 2, 3}

numbers.add(4)

print(numbers)
# {1, 2, 3, 4}
```

### Adding multiple elements

We can use `update()` to add multiple elements.

```python
numbers = {1, 2, 3}

numbers.update([4, 5, 6])

print(numbers)
# {1, 2, 3, 4, 5, 6}
```

### Removing elements

**`remove()`**

Removes the specified element. If the element does not exist, it raises a `KeyError`.

```python
numbers = {1, 2, 3, 4}

numbers.remove(2)

print(numbers)
# {1, 3, 4}
```

**`discard()`**

Removes the specified element. If the element does not exist, it does not raise an error.

```python
numbers = {1, 2, 3, 4}

numbers.discard(5)

print(numbers)
# {1, 2, 3, 4}
```

### Clearing a set

`clear()` removes all elements from a set.

```python
numbers = {1, 2, 3}

numbers.clear()

print(numbers)
# set()
```

### Set operations

Sets support mathematical operations such as union, intersection and difference.

**Union (`|`)**

Combines all unique elements from both sets.

```python
A = {1, 2, 3}
B = {3, 4, 5}

print(A | B)
# {1, 2, 3, 4, 5}
```

**Intersection (`&`)**

Returns only the elements that are common to both sets.

```python
A = {1, 2, 3}
B = {3, 4, 5}

print(A & B)
# {3}
```

**Difference (`-`)**

Returns elements that are in the first set but not in the second set.

```python
A = {1, 2, 3}
B = {3, 4, 5}

print(A - B)
# {1, 2}
```

### Important observations

- Sets do not support indexing because they are unordered.
- Sets do not allow duplicate elements.
- An empty set is created using `set()`, not `{}`.

```python
x = {}
y = set()

print(type(x)) # dict
print(type(y)) # set
```

---

# 4. Dictionaries

A dictionary is a collection of key-value pairs. It is mutable and stores data in a key-value format, where each key must be unique.

### Key points

- Mutable.
- Stores data in key-value pairs.
- Keys must be unique.
- Supports different data types.
- Accessed using keys, not indexes.
- Maintains insertion order in modern Python (3.7 and later).

### Example

```python
student = {
    "name": "Steve",
    "age": 20,
    "grade": "A"
}

print(student["name"])
print(student["age"])
```

Output:

```text
Steve
20
```

### Accessing dictionary values

We use the corresponding key to access a value.

```python
students = {
    "Hermione": "Gryffindor",
    "Harry": "Gryffindor",
    "Ron": "Gryffindor",
    "Draco": "Slytherin"
}

print(students["Hermione"])
print(students["Harry"])
print(students["Ron"])
print(students["Draco"])
```

Output:

```text
Gryffindor
Gryffindor
Gryffindor
Slytherin
```

### Iterating through a dictionary

When we use a `for` loop directly on a dictionary, it iterates through its keys.

```python
for i in students:
    print(i)
```

Output:

```text
Hermione
Harry
Ron
Draco
```

To access the values, we can use the keys.

```python
for i in students:
    print(students[i])
```

Output:

```text
Gryffindor
Gryffindor
Gryffindor
Slytherin
```

### List of dictionaries

We can store multiple dictionaries inside a list.

```python
students = [
    {"name": "Hermione", "house": "Gryffindor", "patronus": "Otter"},
    {"name": "Harry", "house": "Gryffindor", "patronus": "Stag"},
    {"name": "Ron", "house": "Gryffindor", "patronus": "Jack Russell terrier"},
    {"name": "Draco", "house": "Slytherin", "patronus": None}
]
```

Here, each element of the list is a dictionary.

We can access the elements using both list indexes and dictionary keys.

```python
print(students[0]["name"])
# Hermione

print(students[1]["house"])
# Gryffindor

print(students[3]["patronus"])
# None
```

### The `.get()` method

The `.get()` method is used to retrieve a value using its key.

It can also provide a default value if the key does not exist.

```python
marks = {
    "Steve": 85,
    "John": 72,
    "David": 91
}

name = input("Enter student name: ")

print(marks.get(name, "Student not found"))
```

If the user enters `Steve`:

```text
85
```

If the user enters `Alex`:

```text
Student not found
```

**Important difference:**

- `dictionary[key]` raises a `KeyError` if the key does not exist.
- `dictionary.get(key, default)` returns the default value instead.

### The `.update()` method

We can add new key-value pairs or modify existing ones using `.update()`.

```python
student = {
    "name": "Steve",
    "age": 20
}

student.update({
    "age": 21,
    "course": "Computer Science",
    "grade": "A"
})

print(student)
```

Output:

```text
{'name': 'Steve', 'age': 21, 'course': 'Computer Science', 'grade': 'A'}
```

**Another way to use `.update()`**

```python
student = {
    "name": "Steve",
    "age": 20
}

student.update(age=21, grade="A")
```

### The `.keys()` method

Returns all the keys in a dictionary.

```python
student = {
    "name": "Steve",
    "age": 20,
    "course": "Computer Science"
}

print(student.keys())
```

Output:

```text
dict_keys(['name', 'age', 'course'])
```

We can also use a loop to access each key.

```python
for x in student.keys():
    print(x)
```

Output:

```text
name
age
course
```

**Checking whether a key exists**

We can use `in` to check whether a key exists in a dictionary.

```python
if "name" in student.keys():
    print("Key exists")
else:
    print("Key doesn't exist")
```

We can also write this more simply:

```python
if "name" in student:
    print("Key exists")
```

Both check whether the key exists.

### The `.pop()` method

`.pop()` removes a specified key and returns its corresponding value.

```python
Words = {
    "PAIR": 4,
    "HAIR": 4,
    "CHAIR": 5
}

def Points(guess):
    return Words[guess]

while len(Words) > 0:
    print(f"{len(Words)} words left")
    guess = input("Enter your guess: ")

    if guess in Words.keys():
        print(f'''Good job!
You scored {Points(guess)} points''')

        Words.pop(guess)
```

Here:

1. `Words.keys()` gives the available keys.
2. `if guess in Words.keys()` checks whether the entered word exists.
3. `Points(guess)` retrieves the corresponding score.
4. `Words.pop(guess)` removes the guessed word from the dictionary.

### The `.clear()` method

Removes all key-value pairs from a dictionary.

```python
Words = {
    "PAIR": 4,
    "HAIR": 4,
    "CHAIR": 5
}

Words.clear()

print(Words)
# {}
```

### The `.items()` method

Returns all key-value pairs in a dictionary.

```python
student = {
    "name": "Steve",
    "age": 20,
    "course": "Computer Science"
}

print(student.items())
```

Output:

```text
dict_items([
    ('name', 'Steve'),
    ('age', 20),
    ('course', 'Computer Science')
])
```

**Important:** Each key-value pair is returned as a tuple.

We can use two variables in a `for` loop to access the key and value separately.

```python
for x, y in student.items():
    print(x, y)
```

Output:

```text
name Steve
age 20
course Computer Science
```

### Iterating through keys and values together

```python
marks = {
    "Steve": 85,
    "John": 72,
    "David": 91
}

for name, mark in marks.items():
    print(f"{name} scored {mark} marks")
```

Output:

```text
Steve scored 85 marks
John scored 72 marks
David scored 91 marks
```

---

# 5. Quick Revision

## Tuple

| Feature | Description |
|---|---|
| Mutable? | No |
| Ordered? | Yes |
| Duplicates? | Allowed |
| Syntax | `()` |
| Access | Index |
| Main methods | `count()`, `index()` |

## Set

| Feature | Description |
|---|---|
| Mutable? | Yes |
| Ordered? | No |
| Duplicates? | Not allowed |
| Syntax | `{}` |
| Access | No indexing |
| Main methods | `add()`, `update()`, `remove()`, `discard()`, `clear()` |

## Dictionary

| Feature | Description |
|---|---|
| Mutable? | Yes |
| Ordered? | Yes, in modern Python |
| Keys | Must be unique |
| Values | Can be duplicated |
| Syntax | `{key: value}` |
| Access | Keys |
| Main methods | `get()`, `update()`, `keys()`, `items()`, `pop()`, `clear()` |

## Important differences to remember

| Operation | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Add an element | `append()` | Not directly | `add()` | Assign a new key |
| Modify an element | Yes | No | Yes, by removing/adding | Yes |
| Remove an element | `remove()` / `pop()` | Not directly | `remove()` / `discard()` | `pop()` |
| Access by index | Yes | Yes | No | No |
| Allow duplicates | Yes | Yes | No | Keys: No; Values: Yes |

**Remember:**

- List: Ordered and mutable.
- Tuple: Ordered and immutable.
- Set: Unordered and contains unique elements.
- Dictionary: Stores data as key-value pairs.
