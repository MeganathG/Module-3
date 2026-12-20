# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
s = "google"
rev = ""

for i in s:
    rev = i + rev

if s == rev:
    print("Palindrome")
else:
    print("Not a Palindrome")

## Output
<img width="1287" height="877" alt="image" src="https://github.com/user-attachments/assets/2b21dcf9-687b-43ec-9c75-63de7b281962" />


## Result
thus the Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.


