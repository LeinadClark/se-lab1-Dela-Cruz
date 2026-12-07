## About me
- **Name:** Leinad Clark Dela Cruz
- **Section:** BSCS 3213L
- **Goal for this course:** Build reliable software, data driven tools, and hardware connected applications using disciplined Git workflows while verifying AI generated code through thorough testing.

## Project idea
- **App:** LabOps
- **Who it helps:** Helps computer laboratory instructors, technical staff, and students track workstation status, report hardware or software issues, and keep every computer lab ready so every student has a working PC during class.

## Setup
```text
git version 2.47.0.windows.1
Python 3.12.10
1.149.0
fd90a6deb021003d28f232fd2199a70348aa3d28
x64
```

## Reflection

1. **What did the AI get right, and what did it get wrong or leave out?**
   The AI generated a clean and accurate `average(grades)` function that used `sum(grades) / len(grades)` and properly guarded against an empty list by returning `0`. However, it left out automated unit tests and input validation for non-numeric elements, which meant I still had to write my own test cases to verify its behavior.

2. **Why should you write tests before trusting AI-generated code?**
   AI-generated code can appear convincing at first glance while quietly failing on edge cases or specific lab rules. Writing and running unit tests before trusting the output ensures the code actually meets every requirement instead of relying on guesswork.

3. **Why does it matter that your commits show your real name and email?**
   Recording your real name and GitHub email on every commit creates clear accountability and accurate authorship history across a project. It also links your contributions directly to your GitHub profile so instructors and future employers can verify your work.
