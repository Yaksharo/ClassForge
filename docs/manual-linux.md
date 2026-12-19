# ClassForge for Linux: instruction manual

ClassForge keeps your class records (grades, attendance and seating) on your own
computer and prints them on your school's letterhead. It works without an
internet connection and without an account.

*Using the other version? See the [Windows manual](manual-windows.md).*
*The screenshots show made-up sample classes and students.*

## Contents

1. [Install](#1-install)
2. [Find your way around](#2-find-your-way-around)
3. [Set up before your first class](#3-set-up-before-your-first-class)
4. [Classes (Dashboard)](#4-classes-dashboard)
5. [Add students (Import Students)](#5-add-students-import-students)
6. [Enter scores (Gradesheet)](#6-enter-scores-gradesheet)
7. [One student's grades (Student Grade)](#7-one-students-grades-student-grade)
8. [Attendance](#8-attendance)
9. [Seating](#9-seating)
10. [Reports and exports](#10-reports-and-exports)
11. [Final grades (Summary)](#11-final-grades-summary)
12. [Printing, paper size and PDF](#12-printing-paper-size-and-pdf)
13. [Back up and restore](#13-back-up-and-restore)
14. [Updates](#14-updates)
15. [Where your data is kept](#15-where-your-data-is-kept)
16. [How grades are calculated](#16-how-grades-are-calculated)
17. [Troubleshooting](#17-troubleshooting)

## 1. Install

**You need:** A 64-bit Linux distribution from 2024 or later (glibc 2.39 or newer, as in Ubuntu 24.04, Fedora 40 or Debian 13). Everything else ClassForge needs is inside the AppImage.

1. Download **`ClassForge-<version>-x86_64.AppImage`** from the
   [latest release](https://github.com/Yaksharo/ClassForge/releases/latest).
2. Move it to a folder of your own that it can stay in, for example
   `~/Applications` (create the folder if needed). Keep it in your home folder:
   updates replace this file, so ClassForge must be able to write to its folder.
3. Make it executable: right-click it > **Properties** > turn on
   **Executable as Program** (or **Allow executing file as program**). In a
   terminal: `chmod +x ~/Applications/ClassForge-*-x86_64.AppImage`
4. Double-click it. The first time, it adds **ClassForge** to your app menu, so
   later you can start it from there.

If it doesn't start, some distributions need FUSE 2 for AppImages: install the
`libfuse2` (Ubuntu/Debian) or `fuse-libs` (Fedora) package.

To uninstall, delete the AppImage file. Your data stays in the folders below
until you delete them.

## 2. Find your way around

The sidebar on the left has one page for each job. Most pages start with a
**Class** list: choose the class to work on there, and the other pages follow
the same choice.

| Page | What you do there |
| --- | --- |
| **Dashboard** | Create, edit, archive and open classes |
| **Gradesheet** | Add score columns and type in scores |
| **Student Grade** | See one student's scores and grades |
| **Attendance** | Record who was present, late, absent or excused |
| **Seating** | Draw the room and seat the students |
| **Reports** | Export to Excel/CSV and print rosters and receipts |
| **Summary** | See and print Midterm, Final-Term and Final Semestral grades |
| **Import Students** | Bring in a class list from a file |
| **Settings** | Names, grading table, paper, letterhead, backups, updates |

Click the sidebar button at the top left of the window to hide or show the sidebar. ClassForge reopens the window the way you left it: maximized, or at its last size.

You can choose a light or dark look in **Settings > General > Theme**.

![The Dashboard in the dark theme](images/linux/dashboard-dark.png)

## 3. Set up before your first class

Open **Settings** and fill in, once:

- **General > People:** your name as instructor, and the Assistant Dean, Dean
  and college abbreviation. They are printed under the grade sheets.
- **General > Program Heads:** add each program head with their program (for
  example *BSIT*). On the Summary page you pick the right one for each class.
- **Grading:** the passing cutoff (75% unless your school uses another) and the
  table that turns a percentage into a grade (1.00 to 5.00). Change it only if
  your school's table is different. Changes save when you leave a field.
- **Print:** the paper size (A4 or Long), and your school's header and footer
  images if you don't want the built-in ones. Wide images work best.

![Settings, General tab](images/linux/settings-general.png)

![Settings, Grading tab with the grade conversion table](images/linux/settings-grading.png)

## 4. Classes (Dashboard)

Click **New Class** and fill in the subject code, title, section, academic year
and term, then choose the grading scheme:

- **Lec-Lab**: lecture and laboratory parts.
- **Pure Lecture**: lecture only.

The scheme is set for the whole semester: Midterm and Final-Term always use the
same one. Each class card shows its section, year and number of students. Use
the **⋮** menu on a card to edit the class or **archive** it at the end of the
semester. Archived classes leave the Dashboard but are kept; restore or delete
them in **Settings > Archived**.

![The Dashboard with three classes](images/linux/dashboard.png)

## 5. Add students (Import Students)

1. Choose the **Class**.
2. Click **Choose File…** and pick a class list: a **CSV** or **Excel (XLSX)**
   file with a *Name* column (and optionally *Student Number*), or the
   registrar's **PDF** class list (a text PDF, not a scanned picture).
3. Click **Validate**. ClassForge shows every row it found, and marks problems
   such as duplicates and students already enrolled.
4. Tick the students to enroll and click **Import**.

A recognized registrar PDF can go straight to its own class, or create the class
for you. Names are written *Surname, Given names M.I.*

![Import Students page](images/linux/import.png)

## 6. Enter scores (Gradesheet)

1. Choose the **Class** and the period: **Midterm** or **Final-Term**.
2. Use the **+** button in a category to add a column (a quiz, an activity, a
   project or the examination), and set its **highest possible score** in the top
   row.
3. Type each student's score. **Enter** and the arrow keys move between cells,
   like a spreadsheet. Grades recalculate as you type.

Good to know:

- A **blank** cell means *not recorded yet*. It is not a zero. Type **0** for a
  real zero.
- Each period can have up to 10 quizzes, 10 participation activities, 3 projects
  and 1 examination.
- Click the **lock** button to lock the columns when they are final, so they
  can't be changed by accident. Click it again to unlock.
- Use a student's **Remark** menu to mark them **NA** (non-appearance), **UD**
  (unofficially dropped) or **OD** (officially dropped). A drop in the Midterm
  carries over to the Final-Term.

![Gradesheet with quizzes and activities](images/linux/gradesheet.png)

## 7. One student's grades (Student Grade)

Shows one student at a time: their Midterm, Final-Term and Semestral grades,
their attendance, and every score by category. Use **Previous** and **Next** to
go through the class, for example while talking with a student.

![Student Grade page](images/linux/student-grade.png)

## 8. Attendance

1. Choose the **Class** and the **Session date**, then click **Open Session**.
2. Set each student to **Present**, **Late**, **Absent** or **Excused**.
   **Mark All Present** sets everyone who is still unrecorded to Present, so you
   only change the exceptions.
3. To print a week (or any range of days), set **From** and **To** under
   *Weekly Attendance* and click **Print Weekly Attendance…**

*Unrecorded* is not counted as absent. Each student's totals appear on the
Student Grade page.

![Attendance page](images/linux/attendance.png)

## 9. Seating

1. Choose the **Class**, then click **New Layout** and name it (for example the
   room number). A class can have several layouts.
2. Click a cell to make it a **seat**, the **teacher's desk**, the **board**, an
   **obstacle** or a custom **label**. Turn on **Select** to choose many cells
   and set them all at once. **Add Row / Remove Row / Add Column / Remove Column**
   change the room's size.
3. Click a seat to place a student in it (or to clear it).
4. Lock the layout with the **lock** button, and click **Print Seating Chart…**
   to print it.

Seats with a student are highlighted; a **+** marks an empty seat.

![Seating chart with students in their seats](images/linux/seating.png)

## 10. Reports and exports

On the **Reports** page, for the chosen class and period:

- **Export Gradesheet (XLSX):** the gradesheet as an Excel file, with your
  letterhead as its page header and footer.
- **Export Attendance (CSV):** every student's attendance totals.
- **Print Class Roster…:** the list of enrolled students.
- **Print Acknowledgment Receipt…:** for the selected category (quizzes,
  participation, project), a sheet listing each student's scores with a column
  for their signature, so students can confirm their returned papers.
- **Print Class…:** every acknowledgment receipt of the class, as one document.
- **Print Academic Year…:** tick one or more academic years; every class in them
  is printed, one after another, as one document. Parts with no data yet are
  left out and listed.

![Reports page](images/linux/reports.png)

## 11. Final grades (Summary)

The Summary page shows the Midterm, Final-Term and Final Semestral grades side
by side, with each student's remark (**PASSED**, **FAILED**, **INC** and so on).

1. Choose the **Class** and its **Program Head**.
2. Print the **Final Semestral Grade**, **Midterm Grade** or **Final-Term Grade**
   sheet. They carry the signatories from Settings.
3. **Print Class…** and **Print Academic Year…** print every grade sheet of a
   class or of whole academic years as one document.

![Summary page](images/linux/summary.png)

## 12. Printing, paper size and PDF

Every printed report opens in a **print preview** first, exactly as it will
print: page through it, zoom, change the paper, then print or save it as PDF.

**Paper size:** ClassForge lays reports out for **A4 (210 × 297 mm)** or **Long
/ Folio (8.5 × 13 in)**. Choose your usual paper in **Settings > Print > Paper
size**. To use the other paper for one print only, change it in the preview's
paper list: the report is laid out again at once (Long paper fits more rows on
each page), and Settings keeps its own choice.

![Print preview of a class roster on A4 paper](images/linux/print-preview-a4.png)

![The same roster on Long (8.5 × 13 in) paper](images/linux/print-preview-long.png)

**Print…** opens your system's print dialog, already set to the report's
paper (A4, or Long/Folio 8.5 × 13 in) and orientation. To make a PDF without
printing, use **Save as PDF…**.

Keyboard: **Left/Right** or **Page Up/Page Down** change pages, **Esc** closes
the preview. Use **−**, **Fit** and **+** to zoom.

![Settings, Print tab: paper size and letterhead images](images/linux/settings-print.png)

## 13. Back up and restore

Back up regularly, for example at the end of each week and before the end of
the term, and copy the backup to a flash drive or cloud folder.

- **Settings > Backup > Back Up** saves a copy of everything (classes, grades,
  attendance, seating, settings and letterhead images) in the backups folder.
  **Settings > About > Backups > Open Folder** opens that folder.
- **Settings > Backup > Restore…** replaces **all** current data with a backup
  file. ClassForge checks that the backup is complete before it replaces
  anything.

A backup made on Windows can be restored on Linux, and the other way around.

![Settings, Backup tab](images/linux/settings-backup.png)

## 14. Updates

ClassForge checks for a new version **once a week** when it starts, if the
computer is online. It says something only when there is an update. You can
also check at any time in **Settings > About > Check for Updates**.

Every new version counts, including small fix releases (for example 1.0.1).
When one is available you see what's new, then choose **Update and Restart**
or **Later**.

When you choose **Update and Restart**, ClassForge downloads the new
AppImage into the same folder, checks it against the release's checksum,
replaces the old AppImage with it, and starts the new version. Your classes,
grades and settings are kept. If the download fails or is damaged, nothing is
replaced and your current version keeps working.

If ClassForge says it can't write to the AppImage's folder, move the AppImage
into your home folder (for example `~/Applications`) and try again.

![Settings, About tab with Check for Updates and the data folders](images/linux/settings-about.png)

## 15. Where your data is kept

| What | Where |
| --- | --- |
| Database (all classes, grades, attendance, seating) | `~/.local/share/classforge/classforge.db` |
| Backups | `~/.local/state/classforge/backups` |

Folders starting with a dot are hidden: press **Ctrl+H** in the file manager to
see them. Settings > About has **Open Folder** buttons for both folders.

Everything is in that one database file. Uninstalling ClassForge does not delete
it.

## 16. How grades are calculated

- Each period (Midterm, Final-Term) has four categories: quizzes (or quizzes and
  practical examination for Lec-Lab), class participation, project and
  examination. Each category's scores are turned into a percentage and weighted
  by the class's scheme.
- The weighted total is the **initial grade** (a percentage). The conversion
  table in Settings > Grading turns it into a grade from **1.00** to **5.00**.
  The Final Semestral grade combines both periods.
- A blank score is *missing*, not zero. A student is **INC** for a period while
  the examination, or every project, is still blank.
- Grades are calculated with exact whole numbers, so there are no rounding
  surprises.

## 17. Troubleshooting

- **A printout comes out small or cut off:** check that the paper in the
  preview matches the paper in the printer (A4 or Long), then print again.
- **"Couldn't check for updates":** the computer is offline or GitHub can't be
  reached. Nothing is wrong with ClassForge; it tries again next week, or use
  **Check for Updates** later.
- **A student is INC unexpectedly:** an examination or project score is still
  blank on the Gradesheet.
- **The PDF class list doesn't import:** it is probably a scanned image. Export
  the list from the registrar's system as CSV or Excel instead.
- **Moving to a new computer:** make a backup, install ClassForge on the new
  computer, and use **Restore…** with that backup.

---

ClassForge © 2026 Yaksharo Solutions. MIT License; provided as is, without
warranty.
