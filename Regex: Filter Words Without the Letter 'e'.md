# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
<img width="760" height="292" alt="Screenshot 2026-12-10 212722" src="https://github.com/user-attachments/assets/7c969402-66e6-47e3-8f0a-a7e90ae18925" />

## Output
<img width="307" height="70" alt="Screenshot 2026-12-10 212728" src="https://github.com/user-attachments/assets/35354f6d-9c5f-4f10-a66c-d3f2f9a2d41a" />

## Result
Thus, the Python program to filter out words that do not contain the letter 'e' using regular expressions was written and executed successfully, and the output was verified.
