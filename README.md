
# Python Practice

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white) 

I use this collection to practise Python fundamentals and explore how small changes to the input affect a program. My favourite way to work through an exercise is to predict the output, run the code, then try to break my prediction.

[Browse all files](Python-programs/All%20Python%20Programs.md/) · [Run an example](#run-an-example) · [Try a testing challenge](#try-a-testing-challenge)

## Practice index

| Topic | Exercises |
| :--- | :--- |
| **01 · Basics** | [Python syntax](Python-programs/All%20Python%20Programs.md/python_syntax.md) · [Inspect data types](Python-programs/All%20Python%20Programs.md/datatypes.md) · [Arithmetic operations](Python-programs/All%20Python%20Programs.md/Arithmetic%20Operations.md) |
| **02 · Conversions** | [Integers](Python-programs/All%20Python%20Programs.md/Convert%20to%20integer.md) · [Floats](Python-programs/All%20Python%20Programs.md/Convert_to_float.md) · [Complex numbers](Python-programs/All%20Python%20Programs.md/Convert%20to%20complex.md) · [Booleans](Python-programs/All%20Python%20Programs.md/take%20a%20boolean.md) · [Truncation](Python-programs/All%20Python%20Programs.md/Truncate.md) · [Convert input and add 10](Python-programs/All%20Python%20Programs.md/Convert%20and%20add%2010.md) |
| **03 · Decisions and loops** | [Check the sign](Python-programs/All%20Python%20Programs.md/To%20check%20if%20number%20is%20positive%20or%20negetive.md) · [Even numbers](Python-programs/All%20Python%20Programs.md/Print%20numbers%20from%20list.md) · [Odd numbers](Python-programs/All%20Python%20Programs.md/Print%20only%20Odd%20numbers.md) · [Count items](Python-programs/All%20Python%20Programs.md/Creating%20and%20Counting.md) |
| **04 · Strings** | [First and last letters](Python-programs/All%20Python%20Programs.md/take%20first%20and%20last%20letter.md) · [Change case](Python-programs/All%20Python%20Programs.md/Upper%20and%20Lower%20case.md) · [Count vowels](Python-programs/All%20Python%20Programs.md/Findthevowels.md) · [Reverse without slicing](Python-programs/All%20Python%20Programs.md/Reversing%20without%20slicing.md) · [Check a palindrome](Python-programs/All%20Python%20Programs.md/Check%20whether%20palindrome.md) |
| **05 · Lists** | [Collect five numbers](Python-programs/All%20Python%20Programs.md/Take%205%20numbers%20from%20the%20user%2C%20store%20them%20in%20a%20list%2C%20and%20print%20the%20list.md) · [Append an item](Python-programs/All%20Python%20Programs.md/Add%20a%20new%20number%20to%20the%20list%20and%20print%20it.md) · [Remove the last item](Python-programs/All%20Python%20Programs.md/Remove%20the%20last%20element%20and%20print%20the%20updated%20list.md) · [Sort both ways](Python-programs/All%20Python%20Programs.md/Sort%20the%20list%20in%20ascending%20and%20descending%20order.md) · [Sum a list](Python-programs/All%20Python%20Programs.md/sum%20of%20list.md) · [Convert numeric strings](Python-programs/All%20Python%20Programs.md/covert%20a%20list%20to%20string%20and%20add.md) |
| **06 · Other collections** | [Work with tuples](Python-programs/All%20Python%20Programs.md/Demonstration%20of%20Tuples.md) · [Tuple to list](Python-programs/All%20Python%20Programs.md/convert%20a%20tuple%20into%20list%20and%20add%2010.md) · [Set to list](Python-programs/All%20Python%20Programs.md/covert%20a%20set%20in%20to%20list%20and%20append.md) · [Dictionary keys to list](Python-programs/All%20Python%20Programs.md/Convert%20this%20dictionary's%20keys%20into%20a%20list.md) |

## Run an example

To get a local copy, open PowerShell and run the following commands. Skip this step if you already have the repository open.

```powershell
git clone https://github.com/saqib777/python-practice.git
Set-Location python-practice
```

Most exercises are Markdown files. Open [Check a palindrome](Python-programs/All%20Python%20Programs.md/Check%20whether%20palindrome.md), copy the Python code into a new file named `palindrome.py`, and save it in the repository root. Leave out the Markdown backticks. Run the saved file with Python 3.

```powershell
py palindrome.py
```

Enter `level` at the prompt. The function builds the reversed string one character at a time and compares it with the original. Both strings are `level`, so the comparison returns `True`.

## Try a testing challenge

What happens if you change just one letter? Predict each result before running the palindrome example again.

| Input | Expected result | What it checks |
| :--- | :---: | :--- |
| `racecar` | `True` | Odd length |
| `abba` | `True` | Even length |
| `Level` | `False` | Uppercase and lowercase letters differ |
| `a` | `True` | Single character |
| Press Enter without typing | `True` | An empty string equals its reverse |

**Follow-up exercise**

Make the comparison ignore case and spaces. Use `Never odd or even` as a test case, then decide whether an empty input should still pass.

## Experiments

- [Notes app](Python-programs/All%20Python%20Programs.md/L1%20-%20Notes%20App.md) shows the first draft of a menu-driven program, including pseudocode.
- [Selenium image search](Python-programs/All%20Python%20Programs.md/google_images.py) explores browser automation. The file contains Markdown fences despite its `.py` extension. Copy the Python portion into a clean script and install Selenium before trying it.

