
# Python Variables

Variables are used to store data in a program.

## Example

```python
name = "Steve"
age = 20
```

## Important points

- Variables store values.
- Python automatically determines the data type.
- Variables can be reassigned.

- x = 5  
x = x + 5  #means x is now replaced by x+5
print(x)         

Priority	Operator	 Meaning
1	          ()	     Parentheses
2	          **	     Exponentiation (power)
3	          +x, -x	 Unary plus and minus
4	       *, /, //, %	 Multiplication, division, floor division, modulus (Left to right)
5	           +, -	     Addition and subtraction (Left to right)
6	    <,>,<=,>=,==,!=	 Comparisons
7	          not	     Logical NOT
8	          and	     Logical AND
9	          or	     Logical OR

        
10/3 = 3.3333...

10//3 =	3

10%3 = 1

Which of the following is a valid arithmetic expression in Python?
1. 5(6+3)
2. 2+1*(8-3)  
3. (10-2)(10+2)
Option 2: 2+1*(8-3)
Python requires an explicit * for multiplication.

Python Variables should not start with digits, contain any special characters or be one of the keywords
But can contain underscores.
They are case sensitive. Variable "Name"is different from variable"name"

var = 100 # This creates an integer variable with the assigned value
var = "Hello" #Type is changed to string in here

weight = 55.5 #Type is float
print(int(weight)) 
Here the weight which is assigned a float value will be turned to an integer. The output will be just 55.

In Python, complex number literals use j (or J) as the suffix for the imaginary part rather than i (which is common in mathematics) 

50/5 = 10.0 not 10

9//2 = 4 not 4.0

What will be the output of the program below?
Python
x = 5
y = 10
z = 0.0
print(bool(x == y),bool(x))

bool(x == y) evaluates 5 == 10, which is False, so bool(False) gives False.
bool(x) checks the truthiness of 5. In Python, any non-zero number is truthy, so bool(5) gives True (while a value like z = 0.0 would evaluate to False).
Passing both arguments to print(...) separated by a comma prints them on one line separated by a space: False True.

The output of the below statement will be
(type("10.5"))
Because "10.5" is enclosed in quotation marks ("..."), Python treats it as a string (str), not a floating-point number (float). 

50/5=10.0
51//5=10

Difference between Python versions:

In Python 2.x
Integer / integer = integer
8/3 = 2

In Python 3.x
Integer / integer = float
8/3 = 2.666666


