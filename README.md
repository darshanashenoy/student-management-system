<div align="center">

# 🎓 Student Records Manager

**A tiny, friendly command-line app to manage student marks, built with pure Python.**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Interface-CLI-8A2BE2?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-None-2ea44f?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-ff69b4?style=for-the-badge)

*Add, search, grade and analyse student marks, all from your terminal.*

</div>

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 📋 | **Display all** | View every student with their marks |
| 🏆 | **Highest mark** | Find the top scorer (ties included) |
| 📊 | **Average mark** | Class average at a glance |
| ⭐ | **Above 80** | List students scoring more than 80 |
| 🔍 | **Search** | Look up a student by name |
| ➕ | **Add student** | Add a new name and mark on the fly |
| ➖ | **Remove student** | Delete a student by name |
| 🧮 | **Total marks** | Sum of all marks |
| 🎯 | **Grades** | Automatic A / B / C / D grading |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.x installed on your machine

### Run it

```bash
# clone the repository
git clone https://github.com/<your-username>/<your-repo>.git

# move into the folder
cd <your-repo>

# launch the app
python main.py
```

> 💡 Replace `main.py` with whatever your file is called.

---

## 🖥️ The Menu

```text
1. Display all students
2. Highest mark
3. Average mark
4. Students scoring above 80
5. Search student
6. Add new student
7. Remove a student
8. Total marks
9. Grades
10. Exit
```

Type the number of the option you want and press **Enter**. The menu keeps running until you choose `10`.

---

## 🎬 Sample Output

```text
Enter number 2
Highest scoring student: Anjali marks 95

Enter number 3
Average marks= 83.2

Enter number 9
Arun B
Sneha A
Rahul C
Anjali A
Kiran D
```

---

## 🎯 Grading Scale

| Marks | Grade |
|:-----:|:-----:|
| 90 – 100 | 🥇 **A** |
| 80 – 89 | 🥈 **B** |
| 70 – 79 | 🥉 **C** |
| Below 70 | 📘 **D** |

---

## 🗂️ Starter Data

The app comes preloaded with five students:

| Student | Marks |
|---------|:-----:|
| Arun | 85 |
| Sneha | 92 |
| Rahul | 76 |
| Anjali | 95 |
| Kiran | 68 |

---

## 🧠 How It Works

- Students are stored as a **list of lists**, where each entry is `[name, marks]`.
- Every feature lives in its own **function**, which keeps the code clean and easy to extend.
- A `while True` loop drives the **menu**, and `break` exits it on option 10.

```python
students = [
    ["Arun", 85],
    ["Sneha", 92],
    # ...
]
```

---

## 🛠️ Concepts Practised

`Lists` · `Nested lists` · `Functions` · `Loops` · `Conditionals` · `User input` · `String formatting`

---

## 🔮 Future Ideas

- [ ] Save and load students from a file (CSV or JSON)
- [ ] Sort students by marks or name
- [ ] Input validation for marks (0 to 100)
- [ ] Edit an existing student's marks
- [ ] Case-insensitive search

---

## 🤝 Contributing

Suggestions and improvements are always welcome! Fork the repo, make your changes and open a pull request.

---

<div align="center">

Made with 💜 and Python

⭐ *If you liked this project, consider giving it a star!* ⭐

</div>
