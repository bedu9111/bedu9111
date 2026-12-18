# Student Record Management System for macOS

A native macOS desktop app for managing student records. I started with a menu-driven C++ console program, then built a graphical version using Objective-C++, Cocoa, Metal, and Dear ImGui. The C++ record-management logic is separate from the interface.

## What it does

- Add, edit, and delete student records, with an option to undo a deletion during the current session.
- Filter records by name or department and sort them by ID, name, or CGPA.
- View the highest-scoring student and see performance labels based on CGPA.
- Save records locally to `students.csv` without a database server.

## Build and run

You’ll need a Mac, Git, and the Xcode Command Line Tools. If the command-line tools aren’t installed, run `xcode-select --install` and finish the installation first.

```bash
git clone https://github.com/bedu9111/SRMS-GUI_based-.git
cd SRMS-GUI_based-/Project_2
make
./srms_gui
```

The Makefile is in `Project_2/`, not the repository root. Run the app from that directory as shown above: it reads and writes `students.csv` relative to where you launch it.

## Try the demo

Sign in with username `admin` and password `admin123`. Add a fictional record, find it by department, then delete it and try Undo. Restart the app to see that the restored record was saved.

The login is for the local demo only. Use fictional records, not real student data.

## How it’s built

| File or folder | Role |
| --- | --- |
| `Project_2/SRMS_Core.cpp` and `SRMS.h` | Student records, search, sorting, deletion history, and CSV storage. |
| `Project_2/main_gui.mm` | Connects the C++ logic to the macOS window and renders the interface with Dear ImGui and Metal. |
| `Project_2/imgui/` | Dear ImGui sources and macOS/Metal backends used by the build. |
| `Project_2/Makefile` | Compiles and links the `srms_gui` executable. |

[See the original C++ console version](https://github.com/bedu9111/SRMS-console_based-).
