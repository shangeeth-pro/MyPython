# Python Lists

## 1. Introduction to Lists

A **list** is a collection used to store multiple values in a single variable.

- Lists are ordered.
- Lists are mutable (their elements can be changed).
- Lists allow duplicate values.
- Lists can contain different data types.

### Creating a list

```python
numbers = [15, 20, 96, 32, 17, 43, 67]

names = ["Alice", "Bob", "Charlie"]

mixed = [10, "Hello", 3.14, True]
```

An empty list can also be created:

```python
x = []
```

---

## 2. Accessing List Elements (Indexing)

Each element in a list has an index.

**Important:** Python indexing starts from `0`.

```python
x = [15, 20, 96, 32, 17, 43, 67]

print(x[0])  # 15
print(x[3])  # 32
print(x[6])  # 67
```

### Negative Indexing

Negative indexing allows us to access elements from the end of a list.

- `-1` refers to the last element.
- `-2` refers to the second-last element.
- `-3` refers to the third-last element.

```python
x = [15, 20, 96, 32, 17, 43, 67]

print(x[-1])  # 67
print(x[-2])  # 43
print(x[-3])  # 17
```

---

## 3. List Slicing

Slicing allows us to access a portion of a list.

### Syntax

```python
list[start:end]
```

- `start` – Index where slicing begins (included).
- `end` – Index where slicing stops (excluded).

```python
x = [15, 20, 96, 32, 17, 43, 67]

print(x[0:3])  # [15, 20, 96]
print(x[2:5])  # [96, 32, 17]
print(x[2:7])  # [96, 32, 17, 43, 67]
```

### Omitting start and end

If `start` is omitted, Python starts from the beginning.

If `end` is omitted, Python continues until the end.

```python
print(x[:3])   # [15, 20, 96]
print(x[3:])   # [32, 17, 43, 67]
print(x[:])    # Entire list
```

### Using negative indexes in slicing

```python
print(x[-3:])   # [17, 43, 67]
print(x[:-2])   # [15, 20, 96, 32, 17]
```

**Remember:** The ending index is always excluded.

---

## 4. Modifying List Elements

Lists are mutable, meaning we can change their elements after creating them.

```python
x = [10, 20, 30, 40]

x[1] = 100

print(x)
# [10, 100, 30, 40]
```

We can also modify multiple elements using slicing.

```python
x = [10, 20, 30, 40]

x[1:3] = [200, 300]

print(x)
# [10, 200, 300, 40]
```

---

## 5. Adding Elements to a List

### append()

`append()` adds a single element to the end of a list.

```python
x = [10, 20, 30]

x.append(40)

print(x)
# [10, 20, 30, 40]
```

### insert()

`insert()` adds an element at a specified index.

### Syntax

```python
list.insert(index, element)
```

Example:

```python
x = [10, 20, 30]

x.insert(1, 100)

print(x)
# [10, 100, 20, 30]
```

The existing elements are shifted to make room for the new element.

### extend()

`extend()` adds all elements from another iterable to the end of a list.

```python
x = [10, 20, 30]
y = [40, 50, 60]

x.extend(y)

print(x)
# [10, 20, 30, 40, 50, 60]
```

### List concatenation

We can also combine two lists using the `+` operator.

```python
x = [10, 20, 30]
y = [40, 50, 60]

z = x + y

print(z)
# [10, 20, 30, 40, 50, 60]
```

**Important difference:**

- `append()` adds its argument as one element.
- `extend()` adds each element from the iterable separately.
- `+` creates a new combined list.

Example:

```python
x = [10, 20]

x.append([30, 40])
print(x)
# [10, 20, [30, 40]]
```

Compare with:

```python
x = [10, 20]

x.extend([30, 40])
print(x)
# [10, 20, 30, 40]
```

---

## 6. Removing Elements from a List

### remove()

`remove()` removes the first occurrence of a specified value.

```python
x = [10, 20, 30, 20, 40]

x.remove(20)

print(x)
# [10, 30, 20, 40]
```

**Note:** If the specified value does not exist, Python raises a `ValueError`.

### pop()

`pop()` removes an element using its index and returns the removed value.

```python
x = [10, 20, 30, 40]

a = x.pop(1)

print(a)
# 20

print(x)
# [10, 30, 40]
```

If no index is specified, `pop()` removes the last element.

```python
x = [10, 20, 30]

x.pop()

print(x)
# [10, 20]
```

### del

`del` can delete an element or a portion of a list.

```python
x = [10, 20, 30, 40]

del x[1]

print(x)
# [10, 30, 40]
```

Deleting multiple elements:

```python
x = [10, 20, 30, 40, 50]

del x[1:4]

print(x)
# [10, 50]
```

### clear()

`clear()` removes all elements from a list.

```python
x = [10, 20, 30]

x.clear()

print(x)
# []
```

### Important differences

| Method | Purpose |
|---|---|
| `remove(value)` | Removes the first matching value |
| `pop(index)` | Removes and returns an element |
| `del` | Deletes elements using indexes or slices |
| `clear()` | Removes all elements |

---

## 7. Checking Whether an Element Exists

The `in` operator checks whether a particular element exists in a list.

It returns either `True` or `False`.

```python
x = [10, 20, 30, 40]

print(20 in x)      # True
print(100 in x)     # False
print(50 not in x)  # True
```

Example using `if`:

```python
x = [10, 20, 30, 40]

if 20 in x:
    print("Found")

else:
    print("Not found")
```

---

## 8. Iterating Through a List

We can access each element of a list using a `for` loop.

### Direct iteration

```python
x = [10, 20, 30, 40]

for i in x:
    print(i)
```

Output:

```text
10
20
30
40
```

Here, `i` represents each element of the list during each iteration.

### Iterating using indexes

We can also use `range()` and `len()`.

```python
x = [10, 20, 30, 40]

for i in range(len(x)):
    print(x[i])
```

- `len(x)` returns the number of elements.
- `range(len(x))` generates indexes from `0` to `len(x)-1`.
- `x[i]` accesses the element at index `i`.

---

## 9. Multidimensional Lists (Nested Lists)

A list can contain other lists as its elements.

These are called nested lists.

```python
x = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
```

### Accessing elements

We need two indexes to access an element in this example.

```python
print(x[0])      # [1, 2, 3]
print(x[1])      # [4, 5, 6]

print(x[0][0])   # 1
print(x[1][2])   # 6
print(x[2][1])   # 8
```

The first index selects the inner list.

The second index selects an element inside that inner list.

### Iterating through nested lists

```python
for i in x:
    for j in i:
        print(j)
```

This uses nested `for` loops to access every element.

---

## 10. Useful List Operations

### len()

Returns the number of elements in a list.

```python
x = [10, 20, 30, 40]

print(len(x))
# 4
```

### sum()

Returns the sum of numeric elements.

```python
x = [10, 20, 30]

print(sum(x))
# 60
```

### max()

Returns the largest element.

```python
x = [10, 50, 20, 30]

print(max(x))
# 50
```

### min()

Returns the smallest element.

```python
x = [10, 50, 20, 30]

print(min(x))
# 10
```

### sorted()

Returns a new list containing the elements in sorted order.

```python
x = [30, 10, 40, 20]

y = sorted(x)

print(y)
# [10, 20, 30, 40]
```

The original list remains unchanged.

---

## 11. Important Observations

1. List indexes start from `0`, not `1`.
2. Negative indexing starts from `-1`.
3. The ending index in slicing is excluded.
4. Lists are mutable, so their elements can be modified.
5. `append()` adds an element as a single item, even if that item is another list.
6. `extend()` adds elements individually from another iterable.
7. `remove()` uses a value, whereas `pop()` uses an index.
8. `pop()` returns the removed element.
9. `clear()` empties the list but does not delete the list variable.
10. `sorted()` returns a new list without modifying the original list.

---

## 12. Quick Revision

| Operation | Description |
|---|---|
| `x[i]` | Access element at index `i` |
| `x[-1]` | Access last element |
| `x[a:b]` | Slice a list |
| `x[i] = value` | Modify an element |
| `x.append(a)` | Add one element at the end |
| `x.insert(i, a)` | Insert an element at index `i` |
| `x.extend(y)` | Add elements from another iterable |
| `x.remove(a)` | Remove first occurrence of `a` |
| `x.pop(i)` | Remove and return element at index `i` |
| `del x[i]` | Delete element at index `i` |
| `x.clear()` | Remove all elements |
| `a in x` | Check whether `a` exists |
| `len(x)` | Find the number of elements |
| `sum(x)` | Calculate the sum |
| `max(x)` | Find the largest element |
| `min(x)` | Find the smallest element |
| `sorted(x)` | Return a sorted list |

---

## Reference

- [CS50P – Python Notes](https://cs50.harvard.edu/python/notes/)
- [Python Documentation – Lists](https://docs.python.org/3/tutorial/introduction.html#lists)
