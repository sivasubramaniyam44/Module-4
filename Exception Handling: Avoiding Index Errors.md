# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program

n = int(input()) nums = []

for _ in range(n): nums.append(int(input()))

print(nums)

indexno = int(input()) try: print(nums[indexno]) except IndexError: print(f"{indexno} is not accepted")
## Output
<img width="860" height="435" alt="image" src="https://github.com/user-attachments/assets/d4ce4682-3778-48d2-a8e5-77f479ce8038" />

## Result
Thus the python program is executed successfully.
