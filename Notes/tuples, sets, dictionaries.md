<img width="785" height="417" alt="image" src="https://github.com/user-attachments/assets/cdaf2723-f6c2-4794-b3aa-176c20d7d810" />
<img width="732" height="502" alt="image" src="https://github.com/user-attachments/assets/08042c2e-39d1-4944-a34c-5af0590e1b7e" />

<img width="1102" height="512" alt="image" src="https://github.com/user-attachments/assets/86a083dc-76c8-465a-8573-740b8b5ead8f" />

All can store data of different data types

#dictionary

```python
students = {
    "Hermione": "Gryffindor",
    "Harry": "Gryffindor",
    "Ron": "Gryffindor",
    "Draco": "Slytherin",
}
print(students["Hermione"])
print(students["Harry"])
print(students["Ron"])
print(students["Draco"])

for i in students :
    print(i) #Hermione
             #Harry
             #Ron
             #Draco
             
for i in students :
     print(students[i])    #Gryffindor
                           #Gryffindor
                           #Gryffindor
                           #Slytherin

student = {
    "name": "Steve",
    "age": 20,
    "grade": "A"
}
print(student["name"])
print(student["age"])

students = [
    {"name": "Hermione", "house": "Gryffindor", "patronus": "Otter"},
    {"name": "Harry", "house": "Gryffindor", "patronus": "Stag"},
    {"name": "Ron", "house": "Gryffindor", "patronus": "Jack Russell terrier"},
    {"name": "Draco", "house": "Slytherin", "patronus": None} ]
 
 #list of multiple dictonaries

 #More on dictionaries

marks = {
    "Steve": 85,
    "John": 72,
    "David": 91
}

name = input("Enter student name: ")

print(marks.get(name, "Student not found"))
```
If the user enters Steve:
85

If the user enters Alex:
Student not found
 
You can add or modify several key-value pairs using a single .update().

``` python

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


#Another way to use .update()
student = {
    "name": "Steve",
    "age": 20
}

student.update(age=21, grade="A")

#.keys()
student = {
    "name": "Steve",
    "age": 20,
    "course": "Computer Science"
}

print(student.keys())
#dict_keys(['name', 'age', 'course'])

for x in student.keys():
    print(x)
#name
#age
#course

if "name" in student.keys():
    print("Key exists")
else:
    print("Key doesn't exist")

#.pop() function is used to remove a key from dictonary
Words={"PAIR" : 4, "HAIR" : 4, "CHAIR" : 5}

def Points(guess) :
    return Words[guess]

while len(Words) > 0 :
    print(f"{len(Words)} words left")
    guess = input('Enter your guess')
    
    if guess in Words.keys() :
        
        print(f''' Good job! 
You scored {Points(guess)} points ''')
        Words.pop(guess)

#.clear() removes all keys in dictionary
Words.clear()

#.items
student = {
    "name": "Steve",
    "age": 20,
    "course": "Computer Science"
}

print(student.items())
#dict_items([
#    ('name', 'Steve'),
#    ('age', 20),
#    ('course', 'Computer Science')

Each key-value pair is returned as a tuple.

for x, y in student.items():
    print(x, y)
    
#name Steve
#age 20
#course Computer Science

marks = {
    "Steve": 85,
    "John": 72,
    "David": 91
}

for name, mark in marks.items():
    print(f"{name} scored {mark} marks")
    
'''Steve scored 85 marks
John scored 72 marks
David scored 91 marks'''

```



