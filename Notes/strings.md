#Strings
```python
#String methods
x=input('Enter your name')
y=x.capitalize() #capitalize the first character only
z=x.title()      #capitalize the first charcter of every word
a=x.strip()      #removes the spaces at beginning
b=x.strip().title()  #does both

list1 =['hello', 'hi', 'world']
c=', '.join(list1)
d=' '.join(list1)

print(y)
print(z)
print(a)
print(b)
print(c)
print(d)
'''
Enter your name   nagulan shangeeth
   nagulan shangeeth
   Nagulan Shangeeth
nagulan shangeeth
Nagulan Shangeeth
hello, hi, world
hello hi world '''

#to avoid captilazing issues, space issues, remember .strip().title()

#string slicing
phone= "617-495-1000"
print(phone[0:3]) #617  =print(phone[:3])
print(phone[4:7]) #495
print(phone[8:12]) #1000 =print(phone[8:])

name = "Steve"
age = 20

print(f"My name is {name} and I am {age} years old.")

#My name is Steve and I am 20 years old.
#Here, f allows us to insert variable values inside {}.

name = "Steve"
age = 20

print(f'''My name is {name}.
I am {age} years old.
I am learning Python.''')

My name is Steve.
I am 20 years old.
I am learning Python.
#Notice that ''' allows us to write strings across multiple lines.

def introduce(name, age):
    return f"My name is {name} and I am {age} years old."

result = introduce("Steve", 20)

print(result)

def introduce(name, age):
    return f'''My name is {name}.
I am {age} years old.
I am learning Python.'''

result = introduce("Steve", 20)

print(result)
``` 
