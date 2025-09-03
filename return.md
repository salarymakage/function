
---

## 🔹 Local vs Global Variables

### Local Variables

* **When to use:**

  * Inside a function, for **temporary values**.
  * When the value is only needed for that function’s task.
* **Why:** Keeps code clean, avoids unwanted changes outside the function.

✅ Example:

```python
def calculate_area(radius):
    pi = 3.14       # local variable
    return pi * radius * radius
```

Here `pi` is local → only used inside `calculate_area`.

---

### Global Variables

* **When to use:**

  * For **constants** or values used by many functions.
  * When you want one central place to change a value.
* **Why:** Saves duplication, but should be used carefully (too many globals make code hard to debug).

✅ Example:

```python
PI = 3.14    # global variable

def circle_area(r):
    return PI * r * r
```

Here `PI` is global → shared across all functions.

⚠️ Best practice: **limit global variables**. Use function parameters & returns instead.

---

## 🔹 When to Use `return` vs `print`

* **Use `print()`**

  * When you only want to **display results** to the user.
  * Example: debugging, showing progress.

* **Use `return`**

  * When you want to **use the result later** (store in a variable, do further calculations, pass to another function).
  * Example: mathematical operations, reusable functions.

✅ Example:

```python
def add(a, b):
    return a + b   # return result for later use

x = add(2, 3) * 10
print(x)           # 50
```

❌ If we used `print(a+b)` instead, we couldn’t multiply the result by 10.

---

👉 So in practice:

* **Local variables** → short-term storage inside functions.
* **Global variables** → rarely, for constants or shared config.
* **Return** → whenever you need the result for further use.
* **Print** → only for showing info to the user, not for logic.
