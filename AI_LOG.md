# AI Usage Log

## Entry 1 Week 1 Lab
- **Tool:** GitHub Copilot Chat (MAI Code 2 Flash)
- **What I asked:** Write a Python function average(grades) that returns the average of a list of numbers.
- **What it gave me:** A function checking `if not grades: return 0` before returning `sum(grades) / len(grades)`.
- **What was wrong or missing:** Nothing was broken in the generated logic because it already handled an empty list, though it did not include automated unit tests or type validation for non-numeric inputs.
- **How I checked it:** Created `test_grades.py` with tests for a normal list, a single grade, an empty list, and decimal grades, then ran `python -m pytest` and confirmed all 4 tests passed.
- **What I changed:** Kept the generated `average(grades)` implementation after verifying every line and added my own unit tests in `test_grades.py`.
