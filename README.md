# C++ First Year

My C++ work from the first year of BS Computer Science at FAST-NUCES: lab tasks, assignments, practice programs and small projects. It is kept as a record of how I learned, so expect beginner code.

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![Qt](https://img.shields.io/badge/Qt_6-41CD52?logo=qt&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)

## What is inside

| Folder | Contents |
|---|---|
| [`programming-fundamentals/`](programming-fundamentals) | Semester 1: lab tasks, assignment, course project and lab manual |
| [`object-oriented-programming/`](object-oriented-programming) | Semester 2: classes, inheritance, file handling, lab tasks and contest practice |
| [`app-development/`](app-development) | A first desktop window in Qt 6, with menus, a toolbar and a status bar |
| [`3d-console/`](3d-console) | A starting point for 3D in the console. Not started yet |

```
programming-fundamentals/
  semester-1/
    first-lab-tasks/      the earliest exercises
    lab-tasks/            later labs and a quiz
    single-question/      one stand-alone exercise
    assignment/           the course assignment
    project/              hostel budget planner
    latex/                lab manual and other LaTeX work
object-oriented-programming/
  semester-2/             lab tasks and assignments
  practice/               pointers, recursion, file handling
  inheritance/            practice and Lab 6
  multi-file-classes/     header, implementation and main
  competition/            contest-style problems
  project/                empty placeholder for the OOP project
app-development/note-taking-app/
3d-console/
```

## Good places to start

- **[Expense manager](programming-fundamentals/semester-1/project)**: my Semester 1 project, a hostel budget planner. I later built a bigger one, [ExpenseMate++](https://github.com/RED-Mushaf-Ali-Mir/-ExpenseMate-A-Modern-C-Expense-Management-System).
- **[Lab manual (PDF)](programming-fundamentals/semester-1/latex/lab-manual/Lab_manual.pdf)**: written in LaTeX, with a screenshot for each task.
- **[Inheritance](object-oriented-programming/inheritance)**: practice programs and Lab 6.
- **[Splitting code into files](object-oriented-programming/multi-file-classes)**: a header, an implementation and a main file.

## Compile a program

Most files are single programs:

```bash
g++ object-oriented-programming/inheritance/Inheritance.cpp -o inheritance
./inheritance
```

Some programs use Windows-only headers such as `windows.h` or `conio.h` and only build on Windows.

The Qt window needs Qt 6 and CMake:

```bash
cd app-development/note-taking-app
cmake -B my-build
cmake --build my-build
```

## Author

**Mushaf Ali Mir** · [GitHub](https://github.com/RED-Mushaf-Ali-Mir) · [Portfolio](https://red-mushaf-ali-mir.github.io)
