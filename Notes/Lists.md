#LISTS

<img width="434" height="234" alt="image" src="https://github.com/user-attachments/assets/a9affd95-89d6-46b9-89bf-edf47bd09732" />


```python
x = [15, 20, 96, 32, 17, 43, 67] 
print(x[0]) #15
print(x[3]) #32
print(x[0:3]) 
#[15, 20, 96] 
print(x[2:7]) 
#[96, 32, 17, 43, 67]
print(x[:4])
#[15, 20, 96, 32]
print(x[2:])
#[96, 32, 17, 43, 67]
print(x[2:7:2])
#[96, 17, 67]
print(x[::2])
#[15, 96, 17, 67] 
print(x[-6:-2])
#[20, 96, 32, 17]
print(x[-6:-2:-1])
#[]
print(x[-3:-7:-1])
#[17, 32, 96, 20] 

#APPENDING values to a list
x.append(60) 
print(x)
#[15, 20, 96, 32, 17, 43, 67, 60]

#UPDATING a value in a list
x[2] = 50
print(x)
#[15, 20, 50, 32, 17, 43, 67, 60]

#DELETING a Value from a List
x.remove(20) 
print(x)
#[15, 50, 32, 17, 43, 67, 60]

#REMOVING an element by its index
del x[3]
print(x)
#[15, 50, 32, 43, 67, 60]

#INSERTING a value to certain position
x.insert(1,25)
print(x)
#[15, 25, 50, 32, 43, 67, 60]

print(len(x)) #7

#Lists can contain elements of different data types 
#y = ["Steve", 20, 70.5, True]



students = ["John", "David", "Alex"]

for student in students:
    print(student)

#John
#David
#Alex

#Notice that we didn't need to write students[0], students[1], etc.
#The for loop automatically takes each element from the list.

#Multidimensional List
y=[1,2,3,4,5,6]
z=[7,8,9,10]
y.append(z)
print(y)
#[1, 2, 3, 4, 5, 6, [7, 8, 9, 10]]
# 0  1  2  3  4  5        6

print(y[6]) #[7, 8, 9, 10]
print(y[6][2]) #9

#EXTEND
a=[10,9,8,7]
b=[6,5,4,3,2,1]
a.extend(b)
print(a)
#[10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

print(a+y)
[10, 9, 8, 7, 6, 5, 4, 3, 2, 1, 1, 2, 3, 4, 5, 6, [7, 8, 9, 10]]

print(5 in a) #True

#.pop() removes last element from list
a.pop()
print(a)
#.clear() removes all elements in list
a.clear()
print(a)

```
<img width="970" height="527" alt="Screenshot 2026-12-11 192954" src="https://github.com/user-attachments/assets/8bf24f6c-712f-48b9-a1e0-2b58ef5f1919" />





