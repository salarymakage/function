### 4. Dictionaries (10 min)

#### 1. What is a Dictionary?

* A **dictionary** stores data as **key–value pairs**.
* Keys must be **unique** and usually are strings or numbers.
* Values can be of **any type** (string, int, list, another dict, etc.).
* Useful when we want to quickly **look up values by a key**.

```python
student = {"name": "Alice", "age": 21, "major": "CS"}
print(student)
```

---

#### 2. Accessing Items

```python
print(student["name"])     # "Alice"
print(student["age"])      # 21

# Safer way: get() (avoids error if key is missing)
print(student.get("major"))   # "CS"
print(student.get("grade"))   # None
```

---

#### 3. Updating & Adding Items

```python
student["age"] = 22       # update value
student["grade"] = "A"    # add new key-value pair
print(student)
```

---

#### 4. Deleting Items

```python
# Delete by key
del student["major"]

# Remove and return value
age = student.pop("age")
print("Removed age:", age)
print(student)
```

---

#### 5. Example: Student Information

```python
student = {"name": "Alice", "age": 21, "major": "CS"}
print("Student Name:", student["name"])
print("Student Major:", student["major"])
```

---

#### 6. 🏋️ Mini Exercise

👉 Create a dictionary for your favorite book with **title, author, and year**.
