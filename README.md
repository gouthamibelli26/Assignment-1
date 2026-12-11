# Assignment-1
N PROGRAMMING ASSIGNMENT
Topic: Two Different Examples for Each Collection Data Type in Python
Aim
To understand Python collection data types and write two different programs for each type with their outputs.
Introduction
Python is a high-level, interpreted, and object-oriented programming language. It provides different data types to
store and manage data. Collection data types are used to store multiple values in a single variable.
Python has four main collection data types:
• List
• Tuple
• Set
• Dictionary
Each collection data type has its own properties and uses.
1. LIST
Definition
A list is a collection data type in Python that is used to store multiple elements in a single variable. Lists are
ordered, mutable, and allow duplicate values. Lists are created using square brackets [ ].
Features of List
• Lists are ordered collections.
• Lists are mutable (changeable).
• Lists allow duplicate values.
• Lists can store different types of data.
• List elements can be accessed using index numbers.
• List indexing starts from 0.
Example 1: Creating a List of Student Names
Program
# Creating a list of student names
students = ["Ravi", "Kiran", "Gouthami", "Priya"]
print("Student Names:")
print(students)
print("First Student:", students[0])
print("Second Student:", students[1])
Output
Student Names:
['Ravi', 'Kiran', 'Gouthami', 'Priya']
First Student: Ravi
Second Student: Kiran
Example 2: Performing Operations on a List
Program
# Creating a list of numbers
numbers = [10, 20, 30, 40]
print("Original List:", numbers)
# Adding an element
numbers.append(50)
print("After Adding:", numbers)
# Removing an element
numbers.remove(20)
print("After Removing:", numbers)
# Updating an element
numbers[0] = 100
print("After Updating:", numbers)
# Displaying the final list
print("Final List:", numbers)
Output
Original List: [10, 20, 30, 40]
After Adding: [10, 20, 30, 40, 50]
After Removing: [10, 30, 40, 50]
After Updating: [100, 30, 40, 50]
Final List: [100, 30, 40, 50]
Explanation: append() adds an element, remove() deletes a specified element, and index assignment updates an
existing element. The final print statement displays the modified list.
2. TUPLE
Definition
A tuple is a collection data type in Python used to store multiple elements in a single variable. A tuple is ordered
and immutable, which means its elements cannot be changed after creation. Tuples are created using parentheses
( ).
Features of Tuple
• Tuples are ordered collections.
• Tuples are immutable (unchangeable).
• Tuples allow duplicate values.
• Tuples can store different data types.
• Tuple elements can be accessed using index numbers
• Tuples are useful for storing fixed data.
Example 1: Creating a Tuple of Colors
Program
# Creating a tuple of colors
colors = ("Red", "Green", "Blue", "Yellow")
print("Available Colors:")
Page 2
Python Programming Assignment
print(colors)
print("First Color:", colors[0])
print("Last Color:", colors[3])
print("Total Colors:", len(colors))
Output
Available Colors:
('Red', 'Green', 'Blue', 'Yellow')
First Color: Red
Last Color: Yellow
Total Colors: 4
Explanation: A tuple named colors is created with four colors. Indexing accesses tuple elements, and len() returns
the total number of elements.
Example 2: Performing Tuple Operations
Program
# Creating a tuple of student marks
marks = (85, 90, 75, 90, 95)
print("Student Marks:", marks)
# Counting an element
print("Count of 90:", marks.count(90))
# Finding the index
print("Index of 75:", marks.index(75))
# Finding the length
print("Total Marks Entries:", len(marks))
# Accessing elements
print("First Mark:", marks[0])
print("Last Mark:", marks[-1])
Output
Student Marks: (85, 90, 75, 90, 95)
Count of 90: 2
Index of 75: 2
Total Marks Entries: 5
First Mark: 85
Last Mark: 95
Explanation: count() returns how many times an element appears. index() returns the position of an element. len()
returns the number of elements. Positive and negative indexing access elements from the beginning and end.
3. SET
Definition
A set is an unordered collection data type in Python that stores unique elements. Sets do not allow duplicate
values. Sets are created using curly brackets { } or the set() function.
Features of Set
• Sets are unordered collections.
• Sets are mutable.
• Sets do not allow duplicate elements.
• Sets do not support indexing.
Page 3
Python Programming Assignment
• Sets can store different types of immutable elements.
• Sets are useful for removing duplicate values.
• Sets support union, intersection, and difference operations.
Example 1: Creating a Set of Fruits
Program
# Creating a set of fruits
fruits = {"Apple", "Banana", "Mango", "Orange"}
print("Fruits Set:")
print(fruits)
# Adding an element
fruits.add("Grapes")
print("After Adding:", fruits)
# Removing an element
fruits.remove("Banana")
print("After Removing:", fruits)
# Finding the number of elements
print("Total Fruits:", len(fruits))
Output
Fruits Set:
{'Apple', 'Banana', 'Mango', 'Orange'}
After Adding:
{'Apple', 'Banana', 'Mango', 'Orange', 'Grapes'}
After Removing:
{'Apple', 'Mango', 'Orange', 'Grapes'}
Total Fruits: 4
Explanation: A set named fruits is created. add() inserts a new element, remove() deletes an element, and len()
returns the number of elements. The order of set elements may vary when displayed.
Example 2: Performing Set Operations
Program
# Creating two sets
A = {10, 20, 30, 40}
B = {30, 40, 50, 60}
print("Set A:", A)
print("Set B:", B)
# Union operation
print("Union:", A.union(B))
# Intersection operation
print("Intersection:", A.intersection(B))
# Difference operation
print("Difference:", A.difference(B))
Output
Set A: {10, 20, 30, 40}
Set B: {30, 40, 50, 60}
Union: {10, 20, 30, 40, 50, 60}
Intersection: {30, 40}
Difference: {10, 20}
Page 4
Python Programming Assignment
Explanation: union() combines all unique elements from both sets. intersection() returns the common elements.
difference() returns elements present in the first set but not in the second set. Set display order may vary.
4. DICTIONARY
Definition
A dictionary is a collection data type in Python that stores data in the form of key-value pairs. Every key is unique
and is used to access its corresponding value. Dictionaries are created using curly brackets { }.
Features of Dictionary
• Dictionaries store data in key-value pairs.
• Dictionaries preserve insertion order.
• Dictionaries are mutable.
• Dictionary keys must be unique.
• Values can be duplicated.
• Values can be of different data types.
• Dictionary values can be accessed using their keys.
Example 1: Creating a Student Details Dictionary
Program
# Creating a dictionary of student details
student = {
    "Name": "Gouthami",
    "Age": 19,
    "Branch": "CSE",
    "College": "Shadan College"
}
print("Student Details:")
print("Name:", student["Name"])
print("Age:", student["Age"])
print("Branch:", student["Branch"])
print("College:", student["College"])
Output
Student Details:
Name: Gouthami
Age: 19
Branch: CSE
College: Shadan College
Explanation: A dictionary named student is created. It stores student information as key-value pairs. Keys such as
Name, Age, and Branch are used to access their corresponding values.
Example 2: Performing Dictionary Operations
Program
# Creating an employee dictionary
employee = {
    "ID": 101,
    "Name": "Ravi",
    "Salary": 25000
}
print("Original Employee Details:", employee)
Page 5
Python Programming Assignment
# Adding a new key-value pair
employee["Department"] = "IT"
print("After Adding:", employee)
# Updating an existing value
employee["Salary"] = 30000
print("After Updating:", employee)
# Removing an element
employee.pop("ID")
print("After Removing:", employee)
# Displaying all keys
print("Dictionary Keys:", employee.keys())
# Displaying all values
print("Dictionary Values:", employee.values())
Output
Original Employee Details: {'ID': 101, 'Name': 'Ravi', 'Salary': 25000}
After Adding: {'ID': 101, 'Name': 'Ravi', 'Salary': 25000, 'Department': 'IT'}
After Updating: {'ID': 101, 'Name': 'Ravi', 'Salary': 30000, 'Department': 'IT'}
After Removing: {'Name': 'Ravi', 'Salary': 30000, 'Department': 'IT'}
Dictionary Keys: dict_keys(['Name', 'Salary', 'Department'])
Dictionary Values: dict_values(['Ravi', 30000, 'IT'])
Explanation: A new department is added using a new key. The salary is updated using its key. pop() removes the
specified key-value pair. keys() displays all dictionary keys, and values() displays all dictionary values.
 APPLICATIONS OF COLLECTION DATA TYPES
List
• Storing student names.
• Maintaining shopping lists.
• Storing employee records.
Tuple
• Storing fixed coordinates.
• Storing days of the week.
• Maintaining fixed student details
Set
• Removing duplicate values.
• Finding common elements.
• Performing mathematical set operations.
Dictionary
• Storing student information.
• Managing employee details.
• Maintaining product prices.
Conclusion
Python collection data types are very useful for storing and managing multiple values in a single variable. List,
Tuple, Set, and Dictionary have different features and applications. Lists and dictionaries are mutable, tuples are
immutable, and sets store only unique elements. By using these collection data types, programmers can write
simple, efficient, and organized Python programs.
