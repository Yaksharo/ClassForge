# ClassForge

**Grading, attendance and seating for teachers, on Windows and Linux.**

ClassForge keeps each class's grades, attendance and seating plan on your own
computer, calculates Midterm, Final-Term and Final Semestral grades as you type,
and prints them on your school's letterhead (on A4 or Long/Folio paper) or saves
them as PDF. It works offline and needs no account.

![The Gradesheet on Windows](docs/images/windows/gradesheet.png)

## Download

Get the latest version from the **[Releases page](https://github.com/Yaksharo/ClassForge/releases/latest)**:

| Your computer | Download | Manual |
| --- | --- | --- |
| **Windows** 10 (1809 / LTSC 2019) or 11, 64-bit | `ClassForge-Setup-<version>-x64.exe` | [Windows manual](docs/manual-windows.md) |
| **Linux**, 64-bit (2024 or newer, e.g. Ubuntu 24.04, Fedora 40) | `ClassForge-<version>-x86_64.AppImage` | [Linux manual](docs/manual-linux.md) |

`SHA256SUMS.txt` lists each file's checksum, if you want to check a download.

### Install on Windows

1. Run `ClassForge-Setup-<version>-x64.exe`.
2. Windows SmartScreen may say *"Unknown publisher"* because the installer isn't
   code-signed yet: choose **More info**, then **Run anyway**.
3. Accept the license agreement and click **Install**. No administrator rights
   are needed, and nothing else (no .NET or other runtime) has to be installed.

### Install on Linux

1. Put the AppImage in a folder of your own, for example `~/Applications`.
2. Make it executable (right-click > **Properties** > **Executable as Program**,
   or `chmod +x ClassForge-*-x86_64.AppImage`) and double-click it.
   ClassForge adds itself to your app menu the first time it runs.

Details, and what to do if it doesn't start, are in the manuals.

## Updates

ClassForge checks this page for a new version once a week, and any time you
click **Settings > About > Check for Updates**. Every new version counts, small
fix releases (like 1.0.1) included. The first number goes up for a new
feature of its own, the middle one for additions to existing features, and
the last one for fixes. **Update and Restart** downloads it, checks
its checksum, installs it and opens ClassForge again. Your classes and grades
are kept.

## What it does

| Page | What you do there |
| --- | --- |
| **Dashboard** | Create, edit, archive and open classes, with your own grading schemes |
| **Gradesheet** | Add quizzes, activities, projects and the exam; enter scores; grades update live |
| **Student Grade** | One student's scores, grades and attendance |
| **Attendance** | Daily sessions (Present, Late, Absent, Excused), phone check-in by QR code, and a printable weekly sheet |
| **Seating** | Named room layouts with seats, desk and board; print the seating chart |
| **Reports** | Export the gradesheet (Excel) and attendance (CSV); print rosters and acknowledgment receipts |
| **Summary** | Midterm, Final-Term and Final Semestral grades; print the grade sheets for signing |
| **Import Students** | Bring in a class list from the registrar's PDF, Excel, LibreOffice or CSV |
| **Settings** | Signatories, grade table, paper size, letterhead images, backup and restore, updates |

### Phone check-in

Students can check themselves in: ClassForge shows a QR code for the projector,
and each student scans it with their phone, over your laptop's own Wi-Fi
hotspot. No internet or app is needed. The code changes every 15 seconds and
each student can check in from their own phone only, so nobody checks in a
friend from outside the room. Students type their first and last name once;
no student numbers are needed. See *Check in with phones* in the manuals.

| Windows | Linux |
| --- | --- |
| ![Phone check-in on Windows](docs/images/windows/checkin-running.png) | ![Phone check-in on Linux](docs/images/linux/checkin-running.png) |

Everything printable opens in a print preview first, where you can switch between
A4 and Long (8.5 × 13 in) paper for that print.

| Windows | Linux |
| --- | --- |
| ![Summary on Windows](docs/images/windows/summary.png) | ![Summary on Linux](docs/images/linux/summary.png) |
| ![Seating on Windows](docs/images/windows/seating.png) | ![Seating on Linux](docs/images/linux/seating.png) |

*Screenshots show made-up sample classes and students.*

## Your data

Everything is stored in one database file on your computer, never online:

- **Windows:** `%LOCALAPPDATA%\ClassForge\` (backups in its `backups` folder)
- **Linux:** `~/.local/share/classforge/` (backups in `~/.local/state/classforge/backups`)

Use **Settings > Backup** regularly and keep a copy of the backup somewhere else.
A backup from Windows can be restored on Linux and the other way around.

## Help

Read the [Windows manual](docs/manual-windows.md) or the
[Linux manual](docs/manual-linux.md). To report a problem, open an
[issue](https://github.com/Yaksharo/ClassForge/issues) and say which version and
system you use.

## License

ClassForge © 2026 Yaksharo Solutions. MIT License (see [LICENSE](LICENSE)).
Provided as is, without warranty: check the grades before you submit them.

This repository holds only the releases and the documentation.
