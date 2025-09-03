### 2. Tuples 

#### 1. Immutable vs Mutable

* **Lists** are *mutable* → we can change, add, or remove items.
* **Tuples** are *immutable* → once created, they **cannot be changed**.

  ```python
  # List (mutable)
  fruits = ["apple", "banana"]
  fruits.append("cherry")   # ✅ works

  # Tuple (immutable)
  coordinates = (10.5, 20.3)
  # coordinates[0] = 15.0   # ❌ error: can't modify tuple
  ```

---

#### 2. Use Cases of Tuples

* Store data that **shouldn’t change**.
* Examples:

  * **Coordinates** → `(latitude, longitude)`
  * **Fixed records** → `(day, month, year)` for birthdays
  * **Return multiple values** from a function

---

#### 3. Example: Coordinates

```python
location = (11.5564, 104.9282)   # Phnom Penh coordinates
print("Latitude:", location[0])
print("Longitude:", location[1])
```

---

#### 4. 🏋️ Mini Exercise

👉 Create a tuple for your birthday `(day, month, year)`.
