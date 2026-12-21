# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
with open("story.txt", "r") as file:
    count = 0
    for line in file:
        if not line.startswith('T'):
            count += 1
print("Number of lines not starting with 'T':", count)
```
## Output
```
The sun rises in the east.
A quick brown fox jumps.
Today is a good day.
Python is fun.
Number of lines not starting with 'T': 2
```
## Result
The Python program counting lines in story.txt not starting with 'T' was executed and verified successfully.
