### 📝 Lists in Python

#### 1. What is a List?

A **list** in Python is a collection that allows us to store multiple items in a single variable.

* Lists can hold different data types (numbers, strings, even other lists).
* Lists are **mutable** → we can add, remove, and change items after creation.

---

#### 2. Creating Lists

```python
# Using square brackets []
fruits = ["apple", "banana", "cherry"]

# Using list() function
numbers = list([1, 2, 3, 4, 5])

print(fruits)
print(numbers)
```

---

#### 3. Indexing & Slicing

```python
fruits = ["apple", "banana", "cherry", "mango"]

# Indexing
print(fruits[0])   # first element → "apple"
print(fruits[-1])  # last element → "mango"

# Slicing
print(fruits[1:3])   # from index 1 to 2 → ["banana", "cherry"]
print(fruits[:2])    # first two → ["apple", "banana"]
print(fruits[2:])    # from index 2 onward → ["cherry", "mango"]
```

---

#### 4. Common Operations

```python
students = ["Alice", "Bob", "Charlie"]

# Add element
students.append("David")

# Remove element
students.remove("Bob")

# Pop element (by index or last)
students.pop()        # removes last
students.pop(0)       # removes first

# Sort list
numbers = [4, 2, 9, 1, 5]
numbers.sort()

# Length of list
print("Number of students:", len(students))
print("Sorted numbers:", numbers)
```

---

#### 5. Example: Store Student Names

```python
students = ["Alice", "Bob", "Charlie"]
print("Total students:", len(students))
print("First student:", students[0])
```

---

#### 6. 🏋️ Mini Exercise

👉 Create a fruit list, then **add 3 fruits** and **remove 1 fruit**.

