# 📘 Reference Guide: Python Concepts (Course 7)

## *Google Cybersecurity Certificate – Course 7* 
This repository contains a structured reference guide for Python concepts, focusing on syntax, functions, and methods commonly used in cybersecurity workflows.

---

## 📑 Sections
- Comments
- Conditional Statements
- Iterative Statements
- User-Defined Functions
- Built-in Functions
- Importing Modules & Libraries
- String Methods
- List Methods
- Additional Syntax (Strings & Lists)
- Regular Expressions
- File Operations
- Parsing

---

## 📝 Comments
```python
# Single-line comment
# Print approved usernames
```

*Multi-line comment used for documentation strings*

---

## 🔀 Conditional Statements
```python
if device_id != "la858zn":
    # condition with not equal

elif status == 500:
    # condition checked if previous is False

else:
    # executes if all previous conditions are False

if username == "bmoreno" and login_attempts < 5:
    # both conditions must be True

if status == 100 or status == 102:
    # only one condition must be True

if not account_status == "removed":
    # negates condition
```

---

## 🔁 Iterative Statements
```python
for username in ["bmoreno", "tshah", "elarson"]:
    print(username)

for i in range(10):
    print(i)

while login_attempts < 5:
    print("Try again")

break    # exits loop
continue # skips iteration
```

---

## 🛠️ User-Defined Functions
```python
def greet_employee():
    print("Hello!")

def calculate_fails(total_attempts, failed_attempts):
    fail_percentage = failed_attempts / total_attempts
    return fail_percentage
```

---

## ⚡ Built-in Functions
```python
print("login success")
print(type(51.1))        # float
print(range(0, 5, 1))    # 0,1,2,3,4
print(max(10, 15, 5))    # 15
print(min(10, 15, 5))    # 5
print(sorted([10, 15, 5])) # [5,10,15]
print(str(10))           # "10"
print(len("security"))   # 8
```

---

## 📦 Importing Modules & Libraries
```python
import statistics
from statistics import mean, median
```

---

## 🔤 String Methods
```python
print("Security".upper()) # SECURITY
print("Security".lower()) # security
print("Security".index("c")) # 2
```

---

## 📋 List Methods
```python
username_list = ["elarson", "fgarcia", "tshah"]
username_list.insert(2, "wjaffrey")

username_list.remove("elarson")
username_list.append("btang")

print(username_list.index("tshah")) # 2
```

---

## ➕ Additional Syntax
```python
device_id = "IT" + "nwp12"  # concatenation
users = ["elarson", "bmoreno"] + ["tshah", "btang"]

print("h32rb17"[0])    # h
print("h32rb17"[0:3])  # h32
```

---

## 🔎 Regular Expressions
```python
import re

re.findall("a53", "a53-32c .E")   # ["a53"]
re.findall("\w", "a53-32c .E")    # alphanumeric chars
re.findall("\d", "a53-32c .E")    # digits
re.findall("\s", "a53-32c .E")    # spaces
re.findall("\.", "a53-32c .E")    # periods
re.findall("\w+", "a53-32c .E")   # ["a53","32c","E"]
```

---

## 📂 File Operations
```python
with open("logs.txt", "r") as file:
    file_text = file.read()

with open("update_log.txt", "w") as file:
    file.write("Updated entry")

with open("access_log.txt", "a") as file:
    file.write("jrafael")
```

---

## 🔄 Parsing
```python
approved_users = "elarson,bmoreno,tshah".split(",")
removed_users = "wjaffrey jsoto abernard".split()

approved_users_str = ",".join(["elarson", "bmoreno", "tshah"])
```

---

## ✅ Summary
This guide consolidates Python concepts from **Course 7 of the Google Cybersecurity Certificate**, including:
- Core syntax for comments, conditionals, loops, and functions  
- Common built-in functions and methods for strings and lists  
- Regular expressions for pattern matching  
- File operations and parsing techniques  

It serves as a quick reference for cybersecurity professionals and learners working with Python.

---