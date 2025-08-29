# How to Return Multiple Values from a Function in Python

Read the full blog post here 👉 [How to Return Multiple Values from a Function in Python](https://emitechlogic.com/how-to-return-multiple-values-from-a-function-in-python/)

---

## Quick Summary

In Python, a function can return more than one value. This is commonly done using:

1. **Tuples**
2. **Lists**
3. **Dictionaries**
4. **Objects (Custom Classes)**

### Example: Returning Multiple Values Using a Tuple
```python
def student_info():
    name = "Alice"
    age = 21
    grade = "A"
    return name, age, grade

# Unpacking
n, a, g = student_info()
print(n, a, g)


Example: Returning Multiple Values Using a Dictionary

def student_info():
    return {"name": "Alice", "age": 21, "grade": "A"}

info = student_info()
print(info["name"], info["age"], info["grade"])


For the full tutorial with explanations, visit:
👉 How to Return Multiple Values from a Function in Python (https://emitechlogic.com/how-to-return-multiple-values-from-a-function-in-python/)
