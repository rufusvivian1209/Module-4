# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
my_dict = {'b': 3, 'a': 2, 'd': 1, 'c': 4}

sort_by_keys = dict(sorted(my_dict.items()))

sort_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sort_by_keys)
print("Sorted by Values:", sort_by_values)
## Sample Output
<img width="1920" height="1080" alt="Screenshot (124)" src="https://github.com/user-attachments/assets/423e9509-63a6-40c9-9b3e-08f1ce2993fd" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was successfully executed, and the desired output was obtained.

