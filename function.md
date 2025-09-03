
### 1. Writing Functions (15 min)

#### 1. The `def` Keyword

We define a function in Python with the **`def`** keyword. Functions help us:

* **Organize code** into reusable blocks.
* **Avoid repetition**.
* **Return results** that can be used later.

```python
def say_hello():
    print("Hello, world!")
```

---

#### 2. Function Structure

A function usually has:

1. **Name** – describes what the function does.
2. **Parameters** – input values passed to the function.
3. **Return** – output value sent back to the caller.

```python
def function_name(parameter1, parameter2=default_value):
    # function body
    return result
```

---

#### 3. Parameters in Functions

* **Positional parameters** → order matters
* **Keyword parameters** → use the name when calling
* **Default parameters** → value used if none is given
* **Variable-length arguments** → `*args` and `**kwargs`

```python
# Positional & keyword
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("Alice"))                 # Hello, Alice!
print(greet("Bob", greeting="Hi"))    # Hi, Bob!
```

---

#### 4. Return Values

Functions can return a value to be used later.

```python
def add(a, b):
    return a + b

result = add(5, 3)
print("Result:", result)   # 8
```

---

#### 5. Scope of Variables

* Variables defined **inside a function** are *local* (exist only inside).
* Variables defined **outside** are *global*.

```python
x = 10   # global variable

def test_scope():
    x = 5   # local variable
    print("Inside function:", x)

test_scope()
print("Outside function:", x)
```

---

#### 6. Example: Greeting Function

```python
def greet(name):
    return "Hello " + name

print(greet("Alice"))
print(greet("Bob"))
```

---

#### 7. 🏋️ Mini Exercises

