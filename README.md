# UIU Student Assistant

A desktop app and command-line toolkit for students at United International University. Plan a trimester, check course combinations and see how a possible grade would affect your CGPA.

This is an independent student project. The bundled course, fee, grading and policy files are local reference data. Confirm current requirements with UIU before making academic decisions.

## Run from source

Use Python 3.10 or later with Tkinter. From PowerShell on Windows, run the following commands.

```powershell
git clone https://github.com/arafatislam41/arafat-uiu-student-assistant.git
cd arafat-uiu-student-assistant
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install customtkinter
.\.venv\Scripts\python.exe src/gui.py
```

For the command-line menu, run `.\.venv\Scripts\python.exe src/main.py` in the same directory. Both interfaces import the GUI module, so keep CustomTkinter installed.

## What you can do

| Task | Where to start |
| --- | --- |
| Estimate GPA and CGPA | Enter credits and grades, then try a target GPA or a retake in the command-line menu. |
| Plan courses | Check prerequisites, degree progress and class schedule conflicts. |
| Estimate costs | Compare tuition, waiver and installment scenarios. |
| Track a trimester | Use the desktop app to record results, review trends and export a schedule or academic summary. |

Browse the [grading scale](data/grading.json), [course list](data/courses.json) and [program definitions](data/programs.json) to see which values the calculations use.

## Local records

Start as a guest to explore the app without entering student details. The app keeps its profile and SQLite records in `%LOCALAPPDATA%\UIUStudentAssistant` on Windows, falling back to `~/.uiu_student_assistant` when `LOCALAPPDATA` is unavailable.

Keep personal records and exported reports out of the repository. The [build specification](build.spec) includes only the six reference JSON files from `data/`.

## Test and build

Run these commands from the project root in the same virtual environment.

```powershell
.\.venv\Scripts\python.exe -m pip install pytest pyinstaller
.\.venv\Scripts\python.exe -m pytest tests
.\.venv\Scripts\python.exe -m PyInstaller --clean build.spec
```

PyInstaller writes the Windows app to `dist/UIU-Student-Assistant-V2.exe`. Build output stays local.
