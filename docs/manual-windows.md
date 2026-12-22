# ClassForge for Windows: instruction manual

ClassForge keeps your class records (grades, attendance and seating) on your own
computer and prints them on your school's letterhead. It works without an
internet connection and without an account.

*Using the other version? See the [Linux manual](manual-linux.md).*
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
9. [Check in with phones](#9-check-in-with-phones)
10. [Seating](#10-seating)
11. [Reports and exports](#11-reports-and-exports)
12. [Final grades (Summary)](#12-final-grades-summary)
13. [Printing, paper size and PDF](#13-printing-paper-size-and-pdf)
14. [Back up and restore](#14-back-up-and-restore)
15. [Updates](#15-updates)
16. [Where your data is kept](#16-where-your-data-is-kept)
17. [How grades are calculated](#17-how-grades-are-calculated)
18. [Troubleshooting](#18-troubleshooting)

## 1. Install

**You need:** Windows 10 version 1809 (LTSC 2019) or later, or Windows 11, 64-bit. Nothing else needs to be installed: the installer contains everything ClassForge uses.

1. Download **`ClassForge-Setup-<version>-x64.exe`** from the
   [latest release](https://github.com/Yaksharo/ClassForge/releases/latest).
2. Open it. The installer isn't code-signed yet, so Windows SmartScreen may say
   *"Windows protected your PC"* or *"Unknown publisher"*. Choose **More info**,
   then **Run anyway**.
3. Read and accept the license agreement, then click **Install**. No
   administrator rights are needed: ClassForge installs for your Windows account.
4. Start ClassForge from the **Start menu** (or the desktop shortcut, if you
   ticked it).

To uninstall, use **Settings > Apps > Installed apps > ClassForge > Uninstall**.
Windows asks whether to delete your data too; choose **No** to keep your
classes and grades (for example, to reinstall later).

## 2. Find your way around

The sidebar on the left has one page for each job. Most pages start with a
**Class** list: choose the class to work on there, and the other pages follow
the same choice.

| Page | What you do there |
| --- | --- |
| **Dashboard** | Create, edit, archive and open classes |
| **Gradesheet** | Add score columns and type in scores |
| **Student Grade** | See one student's scores and grades |
| **Attendance** | Record who was present, late, absent or excused, by hand or with students' phones |
| **Seating** | Draw the room and seat the students |
| **Reports** | Export to Excel/CSV and print rosters and receipts |
| **Summary** | See and print Midterm, Final-Term and Final Semestral grades |
| **Import Students** | Bring in a class list from a file |
| **Settings** | Names, grading table, paper, letterhead, backups, updates |

Click **Hide sidebar** at the top of the sidebar to shrink it to icons; click it again to bring the names back. ClassForge reopens the window the way you left it: maximized, or at its last size and place.

You can choose a light or dark look in **Settings > General > Theme**.

![The Dashboard in the dark theme](images/windows/dashboard-dark.png)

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

![Settings, General tab](images/windows/settings-general.png)

![Settings, Grading tab with the grade conversion table](images/windows/settings-grading.png)

## 4. Classes (Dashboard)

Click **New Class** and fill in the subject code, title, section, academic year
and term, then choose the grading scheme. Two come with ClassForge:

- **Lecture-Laboratory**: Quizzes / Practical Examination 20%, Class
  Participation 25%, Project / Assignment 25%, Period Examination 30%.
- **Pure Lecture**: 30%, 15%, 15% and 40% for the same four categories.

The scheme is set for the whole semester: Midterm and Final-Term always use the
same one. Each class card shows its section, year and number of students. Use
the **⋮** menu on a card to edit the class or **archive** it at the end of the
semester. Archived classes leave the Dashboard but are kept; restore or delete
them in **Settings > Archived**.

**Active school year.** Once you have classes from more than one school year,
choose the **Active school year** at the top of the Dashboard. Only that year's
classes can be opened; the others are greyed out, with a button to make their
year active. **All years** keeps every class open.

**Your own grading schemes.** In **Settings > Grading > Grading Schemes** you
can edit a scheme or make a new one: rename its categories, change their
weights (they must total 100%), add or remove categories (up to eight), say
what each category's columns are called ("Quiz" makes Quiz 1, Quiz 2) and how
many columns it may have per term. A changed or new scheme is only used by
classes you create afterwards; classes that already use a scheme keep theirs.

**Changing a class's scheme.** Choose **Change Grading Scheme…** in the class's
**⋮** menu. Pick the new scheme and, for each of the class's categories, the
category its columns move to. Every student's Midterm, Final-Term and semester
grade is shown before and after; nothing changes until you click **Change
Scheme**. Scores are kept: they move with their columns.

![The Dashboard with three classes](images/windows/dashboard.png)

## 5. Add students (Import Students)

1. Choose the **Class**.
2. Click **Choose File…** and pick a class list: the registrar's **PDF** (a
   text PDF, not a scanned picture), or an **Excel** (XLSX or XLS),
   **LibreOffice** (ODS) or **CSV** file. The headings can be worded in many
   ways, and names can be in one column or several.
3. Click **Validate**. ClassForge shows every row it found, and marks problems
   such as duplicates and students already enrolled.
4. Tick the students to enroll and click **Import**.

A recognized registrar PDF can go straight to its own class, or create the class
for you: check its details first, as some PDFs cut long subject titles short.
Names are written *Surname, Given names M.I.* Only names and student numbers are
imported, not phone numbers or emails.

**When a list is unclear.** ClassForge doesn't guess. It asks what each column
holds: choose *Name*, or *Last Name* and *First Name*, then use these columns.
Or ask **Sir Kuz to sort the list**: the assistant reads it and, when it has
several sections, makes an import for each. A warning above the students tells
you when the list's own numbers skip one, so check that nobody is missing.

![Import Students page](images/windows/import.png)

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

![Gradesheet with quizzes and activities](images/windows/gradesheet.png)

### Ask Sir Kuz and Sir Kit (preview)

The round button in the bottom-right corner of every page opens the class
assistant, which has two helpers:

- **Sir Kuz · Records** finds what you need in your class records: missing
  scores, attendance, class standing, imports and how-to help. Answers come
  straight from ClassForge's data.
- **Sir Kit · Writing** turns Sir Kuz's findings into messages you can post:
  reminders, announcements, student notes and class summaries. Always review
  a draft before sending it.

You don't choose between them: each reply shows who answered. Neither one can
change a grade or send anything.

You don't need to open a class or pick a term first. Questions cover every
class and both terms unless you name a term, subject, section or column ("this
class" means the class chosen in the class list). Ask things like:

- *In which sections are there missing quizzes, activities, projects and exams?
  List the term, subject, section and student.*
- *Sino kulang sa quiz?*
- *Who is failing in CT102?* · *Who has 3 or more absences?*
- *Draft reminders for missing scores.* · *Write an attendance warning.*
- *How are my classes doing?*
- *Where do I set the passing percentage?*

Missing scores are listed by term, subject, section and student. A blank
score counts as missing. Excused (EX) and N/A scores don't, and students
marked NA, UD or OD for the term are left out. Each section has a link that
opens its Gradesheet with that class and term chosen; how-to answers have
links to the right page or Settings tab. Links only open pages.

Drafts name the students and use the numbers from your records. Read a draft,
change it if you like, and use **Copy draft** to paste it into your group chat
yourself. **Friendly**, **Formal**, **Shorter** and **Rewrite** word it again.

**Import from the chat.** Use the paperclip, or drop a PDF, Excel, ODS or CSV class
list on the chat. Sir Kuz reads it, works out the subject, section and school
year, and finds the class (or proposes a new one for each section). Choose
**Review and import** to open Import Students with the list filled in; nothing
is added until you choose Import there.

**The panel and the window.** Each time you open the panel it starts a new chat. When you close it, that chat is saved, and the next time the panel opens it starts afresh. The window button at the top right of the panel opens the assistant in its own window and carries on the chat there. Like the Claude app, the window lists your earlier chats on the left, newest first: choose one to read it or carry it on, use **New chat** (Ctrl+N) to start another, or type in **Search chats** to find one. Chats are kept even after you close ClassForge. Delete one message with its trash button, a whole chat with the trash button beside it in the list, or every chat with **Delete all chats**.

While the panel or the window is open, a small language model runs on this
computer to help with unclear questions and the wording of drafts. It works
without the internet, runs in a separate, locked-down process that can't open
your ClassForge data, and stops when you close both. The names and numbers
always come from your records. If the model can't run (for example on a
processor without AVX), the assistant says so and answers from its built-in
rules; drafts then use templates.

## 7. One student's grades (Student Grade)

Shows one student at a time: their Midterm, Final-Term and Semestral grades,
their attendance, and every score by category. Use **Previous** and **Next** to
go through the class, for example while talking with a student.

![Student Grade page](images/windows/student-grade.png)

## 8. Attendance

1. Choose the **Class** and the **Session date**, then click **Open Session**.
2. Set each student to **Present**, **Late**, **Absent** or **Excused**.
   **Mark All Present** sets everyone who is still unrecorded to Present, so you
   only change the exceptions.
3. To print a week (or any range of days), set **From** and **To** under
   *Weekly Attendance* and click **Print Weekly Attendance…**

*Unrecorded* is not counted as absent. Each student's totals appear on the
Student Grade page.

![Attendance page](images/windows/attendance.png)

## 9. Check in with phones

Instead of calling names, you can let students check themselves in: you show a
QR code on the projector, and each student scans it with their phone. The
phones connect to your laptop's own Wi-Fi hotspot, so **no internet and no
app** are needed, on your laptop or on the phones.

### Before the first class

- **Names:** students check in with their **first and last name**, so no
  student numbers are needed. Capitals, accents and spaces don't matter
  (*pena* finds *Peña*), and the first given name is enough (*Ana* finds
  *Ana Marie*). Two students with the same first and last name can't check in
  by phone: the list tells you, and you mark them by hand.
- **Late cutoff:** check-ins more than **15 minutes** after you start are
  marked **Late**. Change it in **Settings > General > Phone Check-in > Late
  after (minutes)**; 0 never marks anyone late.

### Each class

1. On the **Attendance** page, choose the **Class** and **Session date** and
   click **Open Session**.
2. Click **Start Phone Check-in**. If your hotspot isn't on yet, ClassForge
   asks you to turn it on, and goes on **by itself** as soon as it is:

   1. Click **Open Hotspot Settings** in ClassForge's prompt (or open
      **Settings > Network & internet > Mobile hotspot**).
   2. Turn on **Mobile hotspot**.
   3. Under **Properties**, note the **network name** and **password** and
      write them on the board.

   Windows lets **8 phones** join its hotspot at a time. That's enough: each
   student checks in in a few seconds, and the page tells them to turn off
   Wi-Fi so the next ones can join. A class of 60 is done in about 3 to 6
   minutes.

   If your students are already on the same Wi-Fi as your laptop (for example
   the school's), click **Use Another Wi-Fi Network** instead.
3. A window with only the **QR code** opens. Put it on the projector.
   The QR window always stays on top of other windows, so it stays on the projector while you work in other apps. Resize it as you like; **F11** fills the screen and **Esc** goes back.
4. Students join the hotspot, open their phone's **camera** and scan the code.
   The first time, they type their first and last name as on the class list;
   the phone remembers it, so from then on scanning is all they do. The page follows the phone's light or
   dark look.
5. Watch the card above the student list: it counts check-ins and lists each
   one as it comes in, with any refused tries. The marks in the list change by
   themselves.
6. Click **Stop Phone Check-in** when everyone is in (closing the QR window
   does the same). The session stays open, so you can mark the rest by hand,
   for example **Absent**.

![The prompt to turn on the hotspot](images/windows/checkin-hotspot.png)

![Phone check-in running: the count, the check-ins and refused tries](images/windows/checkin-running.png)

![The QR code window for the projector](images/windows/checkin-qr.png)

**The first time** you start phone check-in, Windows Security asks whether
ClassForge may communicate on networks. Tick **both Private and Public
networks** (the hotspot counts as a public network), then click **Allow
access**. Windows asks for an administrator's password if your account isn't
one. If you clicked Cancel by mistake, open **Windows Security > Firewall &
network protection > Allow an app through firewall > Change settings**, find
**ClassForge** and tick both **Private** and **Public**.

### Keeping it fair

- **The code changes every 15 seconds**, so a photo of it sent to a friend
  outside the room stops working within half a minute.
- **One phone per student:** each student can only check in from the phone
  they first used, and a phone can check in only one student. A student who
  tries from another phone appears in the list with **Release Phone**: click
  it if they really changed phones, and their next phone becomes theirs.
  **Settings > General > Phone Check-in > Release All…** frees every phone,
  for example at the start of a new semester.
- A student already marked **Present**, **Late** or **Excused** keeps that mark.
- Phone check-in works only while ClassForge is open and the button says
  **Stop Phone Check-in**.

## 10. Seating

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

![Seating chart with students in their seats](images/windows/seating.png)

## 11. Reports and exports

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

![Reports page](images/windows/reports.png)

## 12. Final grades (Summary)

The Summary page shows the Midterm, Final-Term and Final Semestral grades side
by side, with each student's remark (**PASSED**, **FAILED**, **INC** and so on).

1. Choose the **Class** and its **Program Head**.
2. Print the **Final Semestral Grade**, **Midterm Grade** or **Final-Term Grade**
   sheet. They carry the signatories from Settings.
3. **Print Class…** and **Print Academic Year…** print every grade sheet of a
   class or of whole academic years as one document.

![Summary page](images/windows/summary.png)

## 13. Printing, paper size and PDF

Every printed report opens in a **print preview** first, exactly as it will
print: page through it, zoom, change the paper, then print or save it as PDF.

**Paper size:** ClassForge lays reports out for **A4 (210 × 297 mm)** or **Long
/ Folio (8.5 × 13 in)**. Choose your usual paper in **Settings > Print > Paper
size**. To use the other paper for one print only, change it in the preview's
paper list: the report is laid out again at once (Long paper fits more rows on
each page), and Settings keeps its own choice.

**Fitting one page:** the class roster, acknowledgment receipts and weekly
attendance spread their rows over the whole space between the letterhead and
the footer, so a class of up to about 45 to 50 students prints on one page.
Rows get shorter for a large class (the text a little smaller, never larger),
and only a larger class runs onto a second page. Every other row is lightly
shaded so a row is easy to follow across the page. Weekly attendance prints
upright or sideways, whichever takes fewer pages: a week for a large class
fits upright, and a month for a small class fits sideways. A blank attendance
cell means no record. The seating chart stretches across the whole page.

![Print preview of a class roster on A4 paper](images/windows/print-preview-a4.png)

![The same roster on Long (8.5 × 13 in) paper](images/windows/print-preview-long.png)

**Print…** opens ClassForge's print dialog: choose the printer, the
number of copies and the pages. ClassForge picks the printer's matching paper
(A4, or Long/Folio 8.5 × 13 in) by itself. To make a PDF without printing, use
**Save as PDF…**, or choose *Microsoft Print to PDF* as the printer.

Keyboard: **Page Down / Page Up** change pages, **Ctrl+P** prints, **Ctrl+S**
saves as PDF. Use the zoom slider, **Fit Page** or **Fit Width** to zoom.

![Settings, Print tab: paper size and letterhead images](images/windows/settings-print.png)

## 14. Back up and restore

Back up regularly, for example at the end of each week and before the end of
the term, and copy the backup to a flash drive or cloud folder.

- **Settings > Backup > Back Up** saves a copy of everything (classes, grades,
  attendance, seating, settings and letterhead images) in the backups folder.
  **Settings > About > Backups > Open Folder** opens that folder.
- **Settings > Backup > Restore…** replaces **all** current data with a backup
  file. ClassForge checks that the backup is complete before it replaces
  anything.

A backup made on Windows can be restored on Linux, and the other way around.

![Settings, Backup tab](images/windows/settings-backup.png)

## 15. Updates

ClassForge checks for a new version **once a week** when it starts, if the
computer is online. It says something only when there is an update. You can
also check at any time in **Settings > About > Check for Updates**.

Every new version counts, including small fix releases (for example 1.0.1).
When one is available you see what's new, then choose **Update and Restart**
or **Later**.

When you choose **Update and Restart**, ClassForge downloads the new
installer, checks it against the release's checksum, closes, installs the
update in the background (no windows or questions), and opens again by itself.
Your classes, grades and settings are kept. If the download fails or is damaged,
nothing is installed and your current version keeps working.

![Settings, About tab with Check for Updates and the data folders](images/windows/settings-about.png)

## 16. Where your data is kept

| What | Where |
| --- | --- |
| Database (all classes, grades, attendance, seating) | `%LOCALAPPDATA%\ClassForge\classforge.db` |
| Backups | `%LOCALAPPDATA%\ClassForge\backups` |
| Assistant window chats | `%LOCALAPPDATA%\ClassForge\assistant-history.json` |

`%LOCALAPPDATA%` is usually `C:\Users\<you>\AppData\Local`. Settings > About
has **Open Folder** buttons for both folders.

Everything is in that one database file; the assistant's saved chats are kept
apart from it. Uninstalling ClassForge does not delete them.

**Settings > Storage** frees space: **Clear chat history** deletes the
assistant window's saved chats, and **Clean cache and temporary files** deletes
downloaded updates, caches and leftover temporary files. Each says how much
space it frees and asks first. Neither touches your database, backups, photos,
exports or settings.

## 17. How grades are calculated

- Each period (Midterm, Final-Term) has the categories of the class's grading
  scheme; the two that come with ClassForge have four: quizzes / practical
  examination, class participation, project and examination. Each category's
  scores are turned into a percentage and weighted by the class's scheme.
- The weighted total is the **initial grade** (a percentage). The conversion
  table in Settings > Grading turns it into a grade from **1.00** to **5.00**.
  The Final Semestral grade combines both periods.
- A blank score is *missing*, not zero. A student is **INC** for a period while
  the examination, or every project, is still blank.
- Grades are calculated with exact whole numbers, so there are no rounding
  surprises.

## 18. Troubleshooting

- **A printout comes out small or cut off:** check that the paper in the
  preview matches the paper in the printer (A4 or Long), then print again.
- **"Couldn't check for updates":** the computer is offline or GitHub can't be
  reached. Nothing is wrong with ClassForge; it tries again next week, or use
  **Check for Updates** later.
- **A student is INC unexpectedly:** an examination or project score is still
  blank on the Gradesheet.
- **The PDF class list doesn't import:** it is probably a scanned image. Export
  the list from the registrar's system as CSV or Excel instead.
- **Phones join the hotspot but the page doesn't open:** phones often warn
  that the hotspot has *no internet*; tell students to **stay connected**
  anyway. If it still doesn't open, check the firewall (see *Check in with
  phones*). Students can also type the address shown on the Attendance page
  into the browser.
- **"The port is in use":** another program uses the same port. Choose
  another in **Settings > General > Phone Check-in > Port** (for example 8090).
- **Moving to a new computer:** make a backup, install ClassForge on the new
  computer, and use **Restore…** with that backup.

---

ClassForge © 2026 Yaksharo Solutions. MIT License; provided as is, without
warranty.
