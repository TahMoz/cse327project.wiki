## 1. Coding Standard Overview

- Code layout and formatting

We have strictly followed the **PEP 8** standard across the entire project, including:

- Naming conventions
- Import order
- Commenting practices

---

## 2. Key PEP 8 Rules Followed

### 2.1 Indentation

- Use **4 spaces** per indentation level.

<img width="355" height="71" alt="Screenshot 2025-07-07 111511 (2)" src="https://github.com/user-attachments/assets/901c5ae3-095c-45bc-aafb-6ca344d73655" />

### 2.2 Maximum Line Length

- Limit all lines to a **maximum of 79 characters**.

<img width="355" height="71" alt="Screenshot 2025-07-07 111511 (2)" src="https://github.com/user-attachments/assets/d4d21893-1313-43f3-a1c2-50b5385056e5" />

### 2.3 Blank Lines

- Use **2 blank lines** before top-level functions and classes.
- Use **1 blank line** inside functions to separate logical sections.

<html>
<body>
<!--StartFragment--><h3>2.4 Naming Conventions</h3>

Item | Convention | Example
-- | -- | --
Variable names | snake_case | total_price
Function names | snake_case | calculate_total()
Class names | PascalCase | OrderManager
Constants | UPPER_SNAKE_CASE | MAX_PRODUCTS = 100
Module/file names | snake_case.py | checkout_view.py


<h3>2.5 Import Order</h3>
<ul>
<li>Imports are grouped in this order:
<ol>
<li>Standard library imports</li>
<li>Related third-party imports</li>
<li>Local application imports</li>
</ol>
</li>
</ul>
<!-- notionvc: 6a9911a8-f5e2-4ab9-9509-fb97f86eb758 --><!--EndFragment-->
</body>
</html>

<img width="407" height="101" alt="Screenshot 2025-07-07 111552 (1)" src="https://github.com/user-attachments/assets/802a9315-f39a-4e28-94bb-06597cc67556" />

### 2.6 Whitespace Rules

- ✅ No extra spaces after `,`, `:`, or `=`.
- ✅ Use **1 space around operators**, except for default arguments.

<img width="395" height="122" alt="Screenshot 2025-07-07 111614 (2)" src="https://github.com/user-attachments/assets/ab87b921-6428-48dc-b708-b37ed0f88e65" />

### 2.7 Comments and Documentation

- Use **# comments** only when necessary.
- Write complete sentences with capital letters.

<img width="368" height="52" alt="Screenshot 2025-07-07 111629 (2)" src="https://github.com/user-attachments/assets/4396c7ef-aa7f-4243-b885-6a58618241d4" />

- For functions and classes, use **triple-quoted docstrings**:

<img width="398" height="71" alt="Screenshot 2025-07-07 111649 (2)" src="https://github.com/user-attachments/assets/d12f1b08-d0f3-47ea-8c5b-051509ba8bef" />

### 2.8 File Naming

- All file names follow `snake_case.py` format.

<img width="379" height="71" alt="Screenshot 2025-07-07 111715 (1)" src="https://github.com/user-attachments/assets/2c91e612-8d60-48a0-aa80-6ff6278d6b0a" />

## 3. Example Code Snippet (Following PEP 8)

<img width="460" height="151" alt="Screenshot 2025-07-07 111733 (1)" src="https://github.com/user-attachments/assets/0d76d73d-d528-4e75-baed-12af4bc69bbb" />

## 4. Benefits of Following PEP 8

- Promotes **readability and maintainability**
- Makes it easy for team members to collaborate
- Helps avoid common syntax and formatting errors
- Aligns the codebase with **professional Python development standards**

<html>
<body>
<!--StartFragment--><h2>5. Tools Used to Support PEP 8</h2>

Tool | Purpose
-- | --
VS Code / PyCharm | Editor with built-in PEP 8 linting
flake8 (optional) | Highlight PEP 8 violations (not required but helpful)
Black (optional) | Formatter that enforces PEP 8 (optional for automation)


<!-- notionvc: efbdcc42-15e1-4567-83ef-7028386bdd80 --><!--EndFragment-->
</body>
</html>

## 6. Reference

- Python Software Foundation. (2023). **PEP 8 – Style Guide for Python Code**.
    
    📎 https://peps.python.org/pep-0008/
    
    📎 https://docs.python-guide.org/writing/structure/