Perfect 👍 Let’s build a **“2. Function Parameters (15 min)”** section that continues naturally after your **Writing Functions** topic. I’ll make it clear, structured, and engaging:

---

### 2. Function Parameters (15 min)

#### 1. Positional Arguments

* The most common type of parameter.
* Values are passed **in the same order** as defined.

```python
def greet(first_name, last_name):
    print("Hello,", first_name, last_name)

greet("Alice", "Johnson")   # Positional
```

---

#### 2. Keyword Arguments

* Arguments can be passed using the **parameter name**.
* Order doesn’t matter if you use keywords.

```python
def greet(first_name, last_name):
    print("Hello,", first_name, last_name)

greet(last_name="Johnson", first_name="Alice")
```

---

#### 3. Default Values

* If a parameter is not provided, the **default value** is used.

```python
def introduce(name, age=18):
    print(f"My name is {name} and I am {age} years old.")

introduce("Alice")           # age defaults to 18
introduce("Bob", 25)         # age = 25
```

---

#### 4. Variable-Length Arguments

* Sometimes we don’t know how many arguments will be passed.
* Use **`*args`** → collects extra positional arguments into a tuple.
* Use **`**kwargs`** → collects extra keyword arguments into a dictionary.

```python
def show_args(*args, **kwargs):
    print("Positional args:", args)
    print("Keyword args:", kwargs)

show_args(1, 2, 3, name="Alice", age=21)
# Positional args: (1, 2, 3)
# Keyword args: {'name': 'Alice', 'age': 21}
```

---

#### 5. Example: Default Parameter

```python
def introduce(name, age=18):
    return f"My name is {name} and I am {age} years old."

print(introduce("Alice"))
print(introduce("Bob", 22))
```

---

#### 6. 🏋️ Mini Exercise

👉 Write a function `add_numbers(*args)` that sums **any number of inputs**.

``` -->
