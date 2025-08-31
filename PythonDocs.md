# The Complete Python Mastery Guide

_A comprehensive journey from absolute beginner to Python expert_

---

## Table of Contents

- [Beginner Level (Zero to Intermediate)](#beginner-level-zero-to-intermediate)
- [Intermediate Level](#intermediate-level)
- [Advanced Level](#advanced-level)
- [Expert Level](#expert-level)

---

## Beginner Level (Zero to Intermediate)

### Installation and Setup

```python
# Python can be downloaded from python.org
# Popular IDEs: VS Code, PyCharm, Jupyter Notebook

# Verify installation in terminal:
# python --version
# Python 3.9.7

# Install packages using pip:
# pip install package_name
```

### Basic Syntax

```python
# Python uses indentation for code blocks (typically 4 spaces)
# Comments start with a hash symbol

# This is a single-line comment

"""
This is a multi-line comment
or docstring
"""

def example_function():
    # Indented code block
    print("Hello, World!")  # Statement
    x = 5  # Variable assignment
```

### Basic Data Types

```python
# Numbers
integer_num = 10          # int
float_num = 10.5          # float
complex_num = 3 + 4j      # complex

# Strings
name = "Alice"            # str
multiline_str = """This is
a multi-line
string"""
char = 'a'                # Also str (no char type in Python)

# Boolean
is_valid = True           # bool (capital T)
is_complete = False       # bool (capital F)

# None type
empty_value = None        # Represents absence of value
```

### Operators

```python
# Arithmetic operators
a = 10 + 5    # Addition: 15
b = 10 - 5    # Subtraction: 5
c = 10 * 5    # Multiplication: 50
d = 10 / 3    # Division: 3.333...
e = 10 // 3   # Floor division: 3
f = 10 % 3    # Modulus: 1
g = 2 ** 3    # Exponentiation: 8

# Comparison operators
x = 5
x == 5        # Equal: True
x != 3        # Not equal: True
x > 3         # Greater than: True
x < 10        # Less than: True
x >= 5        # Greater than or equal: True
x <= 5        # Less than or equal: True

# Assignment operators
y = 10        # Simple assignment
y += 5        # Add and assign: y = y + 5 → 15
y -= 3        # Subtract and assign: y = y - 3 → 12
y *= 2        # Multiply and assign: y = y * 2 → 24
y /= 4        # Divide and assign: y = y / 4 → 6.0

# Logical operators
True and False   # Logical AND: False
True or False    # Logical OR: True
not True         # Logical NOT: False

# Identity operators
a is b         # True if both variables point to the same object
a is not b     # True if both variables point to different objects

# Membership operators
"a" in "abc"   # True if sequence contains the value
"d" not in "abc"  # True if sequence doesn't contain the value
```

### Conditional Statements

```python
# Basic if statement
age = 18
if age >= 18:
    print("You are an adult")

# if-else statement
temperature = 25
if temperature > 30:
    print("It's hot outside")
else:
    print("It's not hot outside")

# if-elif-else statement
score = 85
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "D"
print(f"Your grade is {grade}")

# Ternary operator
status = "adult" if age >= 18 else "minor"
```

### Loop Structures

```python
# For loop
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# For loop with range
for i in range(5):        # 0 to 4
    print(i)

for i in range(2, 6):     # 2 to 5
    print(i)

for i in range(0, 10, 2): # 0, 2, 4, 6, 8
    print(i)

# While loop
count = 0
while count < 5:
    print(count)
    count += 1

# Break statement
for num in range(10):
    if num == 5:
        break  # Exit the loop when num is 5
    print(num)

# Continue statement
for num in range(10):
    if num % 2 == 0:
        continue  # Skip even numbers
    print(num)

# Else clause with loops
for num in range(3):
    print(num)
else:
    print("Loop completed")  # Executes when loop finishes normally

# Nested loops
for i in range(3):
    for j in range(2):
        print(f"i={i}, j={j}")
```

### Basic Data Structures

```python
# Lists (mutable, ordered)
fruits = ["apple", "banana", "cherry"]
fruits.append("orange")       # Add item
fruits.remove("banana")       # Remove item
fruits[0] = "avocado"         # Modify item
sliced = fruits[1:3]          # Slicing
fruits_copy = fruits[:]       # Copy list
nested_list = [[1, 2], [3, 4]]

# List methods
fruits.sort()                 # Sort alphabetically
fruits.reverse()              # Reverse order
length = len(fruits)          # Get length
index = fruits.index("cherry")  # Find index

# Tuples (immutable, ordered)
colors = ("red", "green", "blue")
# colors[0] = "yellow"  # This would raise an error
single_item = ("hello",)      # Note the comma for single-item tuple

# Sets (unordered, unique elements)
unique_numbers = {1, 2, 3, 3, 4}  # {1, 2, 3, 4}
unique_numbers.add(5)          # Add element
unique_numbers.remove(3)       # Remove element

# Set operations
a = {1, 2, 3}
b = {3, 4, 5}
union = a | b                  # {1, 2, 3, 4, 5}
intersection = a & b           # {3}
difference = a - b             # {1, 2}
symmetric_diff = a ^ b         # {1, 2, 4, 5}

# Dictionaries (key-value pairs)
person = {
    "name": "Alice",
    "age": 30,
    "city": "New York"
}
person["age"] = 31             # Modify value
person["job"] = "Engineer"     # Add new key-value pair
del person["city"]             # Remove key-value pair

# Dictionary methods
keys = person.keys()           # Get all keys
values = person.values()       # Get all values
items = person.items()         # Get key-value pairs
name = person.get("name")      # Get value, returns None if key doesn't exist
age = person.get("age", 0)     # Get value with default
```

### Functions

```python
# Basic function definition
def greet(name):
    """This function greets the person passed as parameter"""
    return f"Hello, {name}!"

result = greet("Alice")
print(result)

# Function with default parameters
def power(base, exponent=2):
    """Raise base to the power of exponent (default 2)"""
    return base ** exponent

print(power(3))      # 9
print(power(3, 3))   # 27

# Function with variable arguments (*args)
def sum_numbers(*args):
    """Sum any number of arguments"""
    total = 0
    for num in args:
        total += num
    return total

print(sum_numbers(1, 2, 3))    # 6
print(sum_numbers(1, 2, 3, 4, 5))  # 15

# Function with keyword arguments (**kwargs)
def print_info(**kwargs):
    """Print key-value pairs"""
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=30, city="New York")

# Combined parameters
def complex_function(a, b, *args, option=True, **kwargs):
    """Function with all parameter types"""
    print(f"a: {a}, b: {b}")
    print(f"args: {args}")
    print(f"option: {option}")
    print(f"kwargs: {kwargs}")

complex_function(1, 2, 3, 4, 5, option=False, x=10, y=20)

# Lambda functions (anonymous functions)
square = lambda x: x ** 2
print(square(5))  # 25

# Lambda with multiple parameters
multiply = lambda x, y: x * y
print(multiply(3, 4))  # 12

# Often used with higher-order functions
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))  # [1, 4, 9, 16, 25]
even = list(filter(lambda x: x % 2 == 0, numbers))  # [2, 4]
```

### Variable Scope

```python
# Global variable
global_var = "I'm global"

def test_scope():
    # Local variable
    local_var = "I'm local"
    print(local_var)  # Accessible
    print(global_var)  # Global variables are accessible

    # Modifying global variable
    global global_var
    global_var = "Modified global"

    # Nonlocal variable (for nested functions)
    def inner_function():
        nonlocal local_var  # Refers to variable in enclosing scope
        local_var = "Modified local"

    inner_function()
    print(local_var)  # "Modified local"

test_scope()
print(global_var)  # "Modified global"
```

### Modules and Packages

```python
# Importing modules
import math
print(math.sqrt(16))  # 4.0

# Import with alias
import numpy as np
array = np.array([1, 2, 3])

# Import specific functions
from datetime import datetime, date
today = date.today()
now = datetime.now()

# Import all (generally not recommended)
from math import *

# Creating your own module
# Create a file named mymodule.py with:
"""
def greet(name):
    return f"Hello, {name}!"

PI = 3.14159
"""

# Then import it
import mymodule
print(mymodule.greet("Alice"))
print(mymodule.PI)

# Package structure
"""
my_package/
    __init__.py
    module1.py
    module2.py
    subpackage/
        __init__.py
        module3.py
"""

# Import from package
from my_package import module1
from my_package.subpackage import module3
```

### File Handling

```python
# Writing to a file
with open("example.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("This is a second line.\n")

# Reading from a file
with open("example.txt", "r") as file:
    content = file.read()
    print(content)

# Reading line by line
with open("example.txt", "r") as file:
    for line in file:
        print(line.strip())  # strip() removes newline characters

# Appending to a file
with open("example.txt", "a") as file:
    file.write("This is an appended line.\n")

# Different file modes
# "r" - Read (default)
# "w" - Write (overwrites existing file)
# "a" - Append
# "x" - Exclusive creation (fails if file exists)
# "b" - Binary mode
# "t" - Text mode (default)
# "+" - Read and write

# Working with binary files
with open("image.jpg", "rb") as file:
    data = file.read()

# Working with JSON files
import json

# Writing JSON
data = {"name": "Alice", "age": 30, "city": "New York"}
with open("data.json", "w") as file:
    json.dump(data, file, indent=4)

# Reading JSON
with open("data.json", "r") as file:
    loaded_data = json.load(file)
    print(loaded_data["name"])  # Alice
```

### Error and Exception Handling

```python
# Basic try-except
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")

# Multiple exceptions
try:
    # code that might raise exceptions
    value = int("not_a_number")
except (ValueError, TypeError) as e:
    print(f"Error: {e}")

# Specific exception handling
try:
    file = open("nonexistent.txt", "r")
except FileNotFoundError:
    print("File not found!")
except PermissionError:
    print("Permission denied!")
except Exception as e:
    print(f"Unexpected error: {e}")

# Else clause (executes if no exception)
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Division by zero!")
else:
    print(f"Result is {result}")  # Executes if no exception

# Finally clause (always executes)
try:
    file = open("example.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found!")
finally:
    # This always executes, even if there was an exception
    file.close()  # Important for cleanup
    print("Cleanup completed")

# Raising exceptions
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    if age > 150:
        raise ValueError("Age seems unrealistic")
    return age

try:
    validate_age(-5)
except ValueError as e:
    print(e)

# Custom exceptions
class CustomError(Exception):
    """A custom exception class"""
    pass

try:
    raise CustomError("This is a custom error")
except CustomError as e:
    print(f"Caught custom error: {e}")
```

---

## Intermediate Level

### Object-Oriented Programming (OOP)

```python
# Basic class definition
class Dog:
    # Class attribute (shared by all instances)
    species = "Canis familiaris"

    # Constructor method (initializer)
    def __init__(self, name, age):
        # Instance attributes
        self.name = name
        self.age = age

    # Instance method
    def bark(self):
        return f"{self.name} says woof!"

    # Another instance method
    def get_info(self):
        return f"{self.name} is {self.age} years old"

# Creating objects (instances)
dog1 = Dog("Buddy", 3)
dog2 = Dog("Lucy", 5)

print(dog1.bark())  # "Buddy says woof!"
print(dog2.get_info())  # "Lucy is 5 years old"
print(dog1.species)  # "Canis familiaris"

# Inheritance
class Bulldog(Dog):  # Inherits from Dog class
    def __init__(self, name, age, weight):
        # Call parent constructor
        super().__init__(name, age)
        self.weight = weight

    # Method override
    def bark(self):
        return f"{self.name} says grrr!"

    # New method specific to Bulldog
    def snore(self):
        return f"{self.name} is snoring loudly"

bulldog = Bulldog("Spike", 4, 50)
print(bulldog.bark())  # "Spike says grrr!"
print(bulldog.snore())  # "Spike is snoring loudly"

# Multiple inheritance
class Terrier:
    def dig(self):
        return f"{self.name} is digging"

class TerrierBulldog(Bulldog, Terrier):
    pass

mixed = TerrierBulldog("Mix", 2, 40)
print(mixed.bark())  # From Bulldog
print(mixed.dig())   # From Terrier

# Encapsulation (public, protected, private)
class BankAccount:
    def __init__(self, account_holder, balance):
        self.account_holder = account_holder  # Public
        self._balance = balance               # Protected (convention)
        self.__pin = "1234"                   # Private (name mangling)

    # Public method
    def get_balance(self):
        return self._balance

    # Protected method
    def _add_interest(self, rate):
        self._balance += self._balance * rate

    # Private method
    def __validate_pin(self, pin):
        return self.__pin == pin

account = BankAccount("Alice", 1000)
print(account.account_holder)  # Accessible
print(account.get_balance())   # Accessible through method
# print(account.__pin)         # Error: private attribute
# print(account._balance)      # Accessible but against convention

# Polymorphism
class Cat:
    def speak(self):
        return "Meow"

class Duck:
    def speak(self):
        return "Quack"

def animal_sound(animal):
    return animal.speak()

cat = Cat()
duck = Duck()

print(animal_sound(cat))   # "Meow"
print(animal_sound(duck))  # "Quack"

# Special (Magic/Dunder) methods
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Vector({self.x}, {self.y})"

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

    def __len__(self):
        return int((self.x**2 + self.y**2)**0.5)

v1 = Vector(2, 3)
v2 = Vector(1, 2)
v3 = v1 + v2  # Uses __add__
print(v3)     # Uses __str__: "Vector(3, 5)"
print(repr(v3))  # Uses __repr__: "Vector(3, 5)"
print(len(v1))   # Uses __len__: 3 (approx)
```

### Advanced Function Concepts

```python
# map, filter, reduce
from functools import reduce

numbers = [1, 2, 3, 4, 5]

# map: apply function to each element
squared = list(map(lambda x: x**2, numbers))  # [1, 4, 9, 16, 25]

# filter: keep elements that satisfy condition
evens = list(filter(lambda x: x % 2 == 0, numbers))  # [2, 4]

# reduce: apply function cumulatively
sum_all = reduce(lambda x, y: x + y, numbers)  # 15

# List comprehensions
squared = [x**2 for x in numbers]  # [1, 4, 9, 16, 25]
evens = [x for x in numbers if x % 2 == 0]  # [2, 4]
pairs = [(x, y) for x in range(3) for y in range(3)]  # All pairs

# Dictionary comprehensions
squares_dict = {x: x**2 for x in range(5)}  # {0:0, 1:1, 2:4, 3:9, 4:16}
even_squares = {x: x**2 for x in range(10) if x % 2 == 0}  # {0:0, 2:4, 4:16, 6:36, 8:64}

# Set comprehensions
unique_squares = {x**2 for x in [1, 2, 2, 3, 3, 3]}  # {1, 4, 9}

# Generator expressions (memory efficient)
squares_gen = (x**2 for x in numbers)  # Generator object
for square in squares_gen:
    print(square)  # Prints 1, 4, 9, 16, 25

# Can be converted to list if needed
squares_list = list(squares_gen)  # But generator is exhausted now
```

### Decorators

```python
# Basic decorator
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
# Output:
# Something is happening before the function is called.
# Hello!
# Something is happening after the function is called.

# Decorator with arguments
def repeat(num_times):
    def decorator_repeat(func):
        def wrapper(*args, **kwargs):
            for _ in range(num_times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator_repeat

@repeat(num_times=3)
def greet(name):
    print(f"Hello {name}")

greet("Alice")
# Output:
# Hello Alice
# Hello Alice
# Hello Alice

# Class decorator
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.num_calls = 0

    def __call__(self, *args, **kwargs):
        self.num_calls += 1
        print(f"Call {self.num_calls} of {self.func.__name__}")
        return self.func(*args, **kwargs)

@CountCalls
def say_hello():
    print("Hello!")

say_hello()  # Call 1 of say_hello
say_hello()  # Call 2 of say_hello

# Built-in decorators
class MyClass:
    @classmethod
    def class_method(cls):
        print(f"Called class method of {cls}")

    @staticmethod
    def static_method():
        print("Called static method")

    @property
    def value(self):
        return self._value

    @value.setter
    def value(self, new_value):
        self._value = new_value

MyClass.class_method()  # Called class method of <class '__main__.MyClass'>
MyClass.static_method()  # Called static method

obj = MyClass()
obj.value = 10  # Uses setter
print(obj.value)  # Uses getter: 10
```

### Generators and Iterators

```python
# Generator function
def count_up_to(max):
    count = 1
    while count <= max:
        yield count  # Yield makes this a generator function
        count += 1

# Create generator object
counter = count_up_to(5)
print(next(counter))  # 1
print(next(counter))  # 2
for num in counter:   # 3, 4, 5
    print(num)

# Generator expression
squares = (x**2 for x in range(5))
for square in squares:
    print(square)  # 0, 1, 4, 9, 16

# Iterator protocol
class CountDown:
    def __init__(self, start):
        self.current = start
        self.start = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current <= 0:
            raise StopIteration
        else:
            self.current -= 1
            return self.current + 1

countdown = CountDown(3)
for num in countdown:
    print(num)  # 3, 2, 1
```

### Virtual Environments and Dependency Management

```bash
# Create virtual environment
python -m venv myenv

# Activate on Windows
myenv\Scripts\activate

# Activate on Unix/macOS
source myenv/bin/activate

# Install packages
pip install requests numpy pandas

# Generate requirements.txt
pip freeze > requirements.txt

# Install from requirements.txt
pip install -r requirements.txt

# Deactivate virtual environment
deactivate
```

### Standard Library Modules

```python
# os module - operating system interface
import os

current_dir = os.getcwd()  # Get current working directory
os.makedirs("new_dir")     # Create directory
files = os.listdir(".")    # List files in current directory
os.path.join("dir", "file.txt")  # Platform-independent path

# sys module - system-specific parameters
import sys

print(sys.version)        # Python version
print(sys.argv)           # Command line arguments
sys.exit(1)               # Exit program with status code

# datetime module - date and time operations
from datetime import datetime, date, timedelta

now = datetime.now()                      # Current datetime
today = date.today()                      # Current date
tomorrow = today + timedelta(days=1)      # Tomorrow
formatted = now.strftime("%Y-%m-%d %H:%M:%S")  # Format datetime

# json module - JSON encoding/decoding
import json

data = {"name": "Alice", "age": 30}
json_str = json.dumps(data)               # Convert to JSON string
parsed = json.loads(json_str)             # Parse JSON string

# math module - mathematical functions
import math

print(math.sqrt(16))      # 4.0
print(math.sin(math.pi/2))  # 1.0
print(math.factorial(5))  # 120

# random module - random number generation
import random

rand_int = random.randint(1, 10)  # Random integer between 1-10
rand_float = random.random()      # Random float between 0-1
items = [1, 2, 3, 4, 5]
random.shuffle(items)             # Shuffle list
choice = random.choice(items)     # Random element from list

# collections module - specialized container datatypes
from collections import defaultdict, Counter, deque

# defaultdict provides default values for missing keys
word_count = defaultdict(int)
for word in ["apple", "banana", "apple"]:
    word_count[word] += 1  # No KeyError for new words

# Counter counts hashable objects
counter = Counter(["apple", "banana", "apple"])
print(counter)  # Counter({'apple': 2, 'banana': 1})

# deque is a double-ended queue
d = deque([1, 2, 3])
d.append(4)      # Add to right
d.appendleft(0)  # Add to left
d.pop()          # Remove from right
d.popleft()      # Remove from left
```

---

## Advanced Level

### Metaprogramming

```python
# Metaclasses
class Meta(type):
    def __new__(cls, name, bases, dct):
        # Modify class creation
        dct['modified'] = True
        return super().__new__(cls, name, bases, dct)

class MyClass(metaclass=Meta):
    pass

print(MyClass.modified)  # True

# Class decorators
def add_method(cls):
    def new_method(self):
        return "Added method"
    cls.new_method = new_method
    return cls

@add_method
class MyClass:
    pass

obj = MyClass()
print(obj.new_method())  # "Added method"

# Context managers
class FileManager:
    def __init__(self, filename, mode):
        self.filename = filename
        self.mode = mode
        self.file = None

    def __enter__(self):
        self.file = open(self.filename, self.mode)
        return self.file

    def __exit__(self, exc_type, exc_val, exc_tb):
        if self.file:
            self.file.close()

# Using context manager
with FileManager("test.txt", "w") as f:
    f.write("Hello, World!")

# Using contextlib for simpler context managers
from contextlib import contextmanager

@contextmanager
def open_file(filename, mode):
    try:
        f = open(filename, mode)
        yield f
    finally:
        f.close()

with open_file("test.txt", "w") as f:
    f.write("Hello again!")
```

### Testing

```python
# unittest framework
import unittest

def add(a, b):
    return a + b

class TestMathOperations(unittest.TestCase):
    def test_add_positive_numbers(self):
        self.assertEqual(add(2, 3), 5)

    def test_add_negative_numbers(self):
        self.assertEqual(add(-1, -1), -2)

    def test_add_zero(self):
        self.assertEqual(add(5, 0), 5)

    def test_add_invalid_input(self):
        with self.assertRaises(TypeError):
            add("2", 3)

if __name__ == "__main__":
    unittest.main()

# pytest framework (simpler syntax)
# test_math.py
def test_add_positive():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, -1) == -2

# Run with: pytest test_math.py

# Mocking with unittest.mock
from unittest.mock import Mock, patch

def get_data_from_api():
    # Some API call
    return "real data"

def test_api_call():
    with patch('__main__.get_data_from_api') as mock_api:
        mock_api.return_value = "mocked data"
        result = get_data_from_api()
        assert result == "mocked data"
        mock_api.assert_called_once()
```

### Type Hints

```python
# Basic type hints
def greet(name: str) -> str:
    return f"Hello, {name}"

# Multiple types with Union
from typing import Union, List, Dict, Optional

def process_data(data: Union[str, List[str]]) -> int:
    if isinstance(data, str):
        return len(data)
    else:
        return sum(len(item) for item in data)

# Using Optional (equivalent to Union[T, None])
def find_user(user_id: int) -> Optional[str]:
    users = {1: "Alice", 2: "Bob"}
    return users.get(user_id)

# List and Dict type hints
def process_items(items: List[str]) -> Dict[str, int]:
    return {item: len(item) for item in items}

# Class type hints
class Person:
    def __init__(self, name: str, age: int):
        self.name = name
        self.age = age

    def get_info(self) -> str:
        return f"{self.name} is {self.age} years old"

# Type aliases
Vector = List[float]
Matrix = List[Vector]

def add_vectors(a: Vector, b: Vector) -> Vector:
    return [x + y for x, y in zip(a, b)]

# Check types with mypy
# Install: pip install mypy
# Run: mypy your_script.py
```

### Design Patterns

```python
# Singleton pattern
class Singleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

singleton1 = Singleton()
singleton2 = Singleton()
print(singleton1 is singleton2)  # True

# Factory pattern
class Dog:
    def speak(self):
        return "Woof!"

class Cat:
    def speak(self):
        return "Meow!"

def get_pet(pet_type):
    pets = {"dog": Dog, "cat": Cat}
    return pets[pet_type]()

dog = get_pet("dog")
cat = get_pet("cat")
print(dog.speak())  # "Woof!"
print(cat.speak())  # "Meow!"

# Observer pattern
class Subject:
    def __init__(self):
        self._observers = []

    def attach(self, observer):
        self._observers.append(observer)

    def detach(self, observer):
        self._observers.remove(observer)

    def notify(self, message):
        for observer in self._observers:
            observer.update(message)

class Observer:
    def update(self, message):
        print(f"Received message: {message}")

subject = Subject()
observer1 = Observer()
observer2 = Observer()

subject.attach(observer1)
subject.attach(observer2)
subject.notify("Hello observers!")
```

### Concurrency

```python
# Threading (I/O-bound tasks)
import threading
import time

def print_numbers():
    for i in range(5):
        time.sleep(1)
        print(i)

def print_letters():
    for letter in "ABCDE":
        time.sleep(1)
        print(letter)

# Create threads
thread1 = threading.Thread(target=print_numbers)
thread2 = threading.Thread(target=print_letters)

# Start threads
thread1.start()
thread2.start()

# Wait for threads to complete
thread1.join()
thread2.join()

print("Done!")

# Multiprocessing (CPU-bound tasks)
import multiprocessing
import math

def calculate_factorial(n):
    print(f"Calculating factorial of {n}")
    return math.factorial(n)

if __name__ == "__main__":
    numbers = [1000, 2000, 3000, 4000, 5000]

    # Create process pool
    with multiprocessing.Pool() as pool:
        results = pool.map(calculate_factorial, numbers)

    print("Results:", results)

# Asynchronous programming with asyncio
import asyncio

async def fetch_data():
    print("Start fetching")
    await asyncio.sleep(2)  # Simulate I/O operation
    print("Done fetching")
    return {"data": 1}

async def print_numbers():
    for i in range(10):
        print(i)
        await asyncio.sleep(0.25)

async def main():
    # Run tasks concurrently
    task1 = asyncio.create_task(fetch_data())
    task2 = asyncio.create_task(print_numbers())

    # Wait for task1 to complete
    value = await task1
    print(value)

    # Wait for task2 to complete
    await task2

asyncio.run(main())
```

### Descriptors

```python
# Descriptor protocol
class Descriptor:
    def __get__(self, obj, objtype=None):
        print("Getting value")
        return obj._value

    def __set__(self, obj, value):
        print("Setting value")
        obj._value = value

    def __delete__(self, obj):
        print("Deleting value")
        del obj._value

class MyClass:
    attribute = Descriptor()

obj = MyClass()
obj.attribute = 42  # Prints "Setting value"
print(obj.attribute)  # Prints "Getting value" then 42
del obj.attribute  # Prints "Deleting value"

# Property built-in is a descriptor
class Person:
    def __init__(self, name):
        self._name = name

    @property
    def name(self):
        return self._name

    @name.setter
    def name(self, value):
        self._name = value

person = Person("Alice")
print(person.name)  # Uses descriptor getter
person.name = "Bob"  # Uses descriptor setter
```

### Package Development and Distribution

```python
# Project structure
"""
my_package/
    setup.py
    README.md
    LICENSE
    my_package/
        __init__.py
        module1.py
        module2.py
    tests/
        __init__.py
        test_module1.py
"""

# setup.py example
from setuptools import setup, find_packages

setup(
    name="my_package",
    version="0.1.0",
    author="Your Name",
    author_email="your.email@example.com",
    description="A short description of your package",
    long_description=open("README.md").read(),
    long_description_content_type="text/markdown",
    url="https://github.com/yourusername/my_package",
    packages=find_packages(),
    classifiers=[
        "Programming Language :: Python :: 3",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
    ],
    python_requires=">=3.6",
    install_requires=[
        "requests>=2.0.0",
        "numpy>=1.0.0",
    ],
)

# Build and upload to PyPI
# pip install setuptools wheel twine
# python setup.py sdist bdist_wheel
# twine upload dist/*
```

---

## Expert Level

### Integration with Other Languages

```python
# CFFI (C Foreign Function Interface)
from cffi import FFI

ffi = FFI()
ffi.cdef("""
    int printf(const char *format, ...);
""")

C = ffi.dlopen(None)  # Load standard C library
C.printf(b"Hello from C!\n")

# Cython example
# math_utils.pyx
"""
def fibonacci(int n):
    cdef int a = 0, b = 1, i, temp
    for i in range(n):
        temp = a
        a = b
        b = temp + b
    return a
"""

# setup.py for Cython
from setuptools import setup
from Cython.Build import cythonize

setup(
    ext_modules=cythonize("math_utils.pyx")
)

# Build with: python setup.py build_ext --inplace
```

### CPython Internals

```python
# GIL (Global Interpreter Lock)
import threading
import time

def count_down(name, n):
    while n > 0:
        print(f"{name}: {n}")
        n -= 1
        time.sleep(0.1)

# Due to GIL, these won't run truly concurrently for CPU-bound tasks
thread1 = threading.Thread(target=count_down, args=("Thread-1", 5))
thread2 = threading.Thread(target=count_down, args=("Thread-2", 5))

thread1.start()
thread2.start()

thread1.join()
thread2.join()

# Interning (string interning)
a = "hello"
b = "hello"
print(a is b)  # True for short strings (interned)

c = "hello world!"
d = "hello world!"
print(c is d)  # False for longer strings (not interned)

# Manual interning
import sys
e = sys.intern("hello world!")
f = sys.intern("hello world!")
print(e is f)  # True
```

### Optimization and Profiling

```python
# Profiling with cProfile
import cProfile
import re

def test_function():
    result = []
    for i in range(10000):
        result.append(re.compile("foo|bar").match("bar"))
    return result

# Profile the function
cProfile.run('test_function()', sort='cumulative')

# Line profiling with line_profiler
# First install: pip install line_profiler
# Then add @profile decorator to function
"""
@profile
def slow_function():
    total = 0
    for i in range(1000000):
        total += i
    return total
"""

# Run with: kernprof -l -v script.py

# Memory profiling with memory_profiler
# First install: pip install memory_profiler
# Add @profile decorator
"""
@profile
def memory_intensive_function():
    data = [0] * 1000000
    del data
    return None
"""

# Run with: python -m memory_profiler script.py

# Optimization techniques
# 1. Use local variables
def optimized_function():
    local_len = len  # Local reference to built-in
    data = [1, 2, 3, 4, 5]
    for i in range(10000):
        length = local_len(data)  # Faster than len(data)

# 2. Use list comprehensions
# Instead of:
result = []
for i in range(10):
    result.append(i * i)
# Use:
result = [i * i for i in range(10)]

# 3. Use generators for large data
def large_data_processing():
    # Instead of loading all data at once
    with open('large_file.txt') as f:
        for line in f:  # Process line by line
            process_line(line)
```

### Bytecode and Reverse Engineering

```python
# Disassembling bytecode
import dis

def example_function(x):
    return x * 2 + 1

dis.dis(example_function)
# Output:
#   2           0 LOAD_FAST                0 (x)
#               2 LOAD_CONST               1 (2)
#               4 BINARY_MULTIPLY
#               6 LOAD_CONST               2 (1)
#               8 BINARY_ADD
#              10 RETURN_VALUE

# Working with bytecode directly
import types

# Create a code object
code = compile('x * 2 + 1', '<string>', 'eval')

# Execute the code
x = 5
result = eval(code)
print(result)  # 11

# Inspect function properties
print(example_function.__code__.co_code)  # Raw bytecode
print(example_function.__code__.co_varnames)  # Local variables
print(example_function.__code__.co_consts)  # Constants
```

### CPython Development

```python
# Contributing to CPython
"""
1. Fork the CPython repository on GitHub
2. Clone your fork locally
3. Create a virtual environment
4. Build CPython from source
5. Make your changes
6. Run tests
7. Submit a pull request
"""

# Building CPython from source
"""
# On Ubuntu/Debian
sudo apt-get update
sudo apt-get install build-essential git libssl-dev zlib1g-dev \
    libreadline-dev libncurses5-dev libsqlite3-dev

git clone https://github.com/python/cpython
cd cpython
./configure --enable-optimizations
make -j8
sudo make altinstall
"""

# Running tests
"""
./python -m test test_math test_string
"""

# Understanding CPython source structure
"""
cpython/
├── Include/     # Header files
├── Lib/         # Standard library
├── Modules/     # C extension modules
├── Objects/     # Core types and object model
├── Python/      # Interpreter core
└── Programs/    # Main executable
"""
```

---

## Conclusion

This comprehensive guide has taken you from Python basics to expert-level concepts. Remember that mastery comes not just from understanding these concepts, but from applying them in real-world projects. Continue to practice, explore the Python ecosystem, and contribute to the community.

### Additional Resources

1. **Official Documentation**: https://docs.python.org/
2. **Python Package Index (PyPI)**: https://pypi.org/
3. **Real Python Tutorials**: https://realpython.com/
4. **CPython Source Code**: https://github.com/python/cpython
5. **Python Enhancement Proposals (PEPs)**: https://www.python.org/dev/peps/

Happy coding! 🐍
