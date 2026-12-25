# Exam Scheduler

A desktop application that creates exam timetables for a university's student affairs office. It reads classrooms and course registrations from CSV files and generates a schedule with no student conflicts, no consecutive exams and at most two exams per student per day.

Developed as a 6-person team project for SE302 (Software Engineering) at Izmir University of Economics.

## Download
Get **ExamScheduler-Setup-1.0.0.exe** from the [Releases](../../releases) page. The setup includes its own Java runtime, so nothing else needs to be installed. Works on Windows 10 and 11, fully offline.

## Features
- CSV import with line-by-line validation
- Automatic schedule generation with a backtracking algorithm
- Four views: by course, by classroom, by student and by day
- Manual exam moving with the same constraint checks
- Add, edit and delete data
- Export to CSV and PDF
- Built-in user manual, automatic saving with SQLite

## Tech stack
Java 21 · JavaFX 21 · SQLite · OpenPDF · JUnit 5 · Maven · jpackage · Inno Setup

## My contributions
- Set up the Maven/JavaFX project structure and package layout
- Wrote the core model classes and the central data manager
- Implemented manual exam moving with constraint checking and rollback, with unit tests
- Added the application icon to the window, the executable and the installer

## Build and run
Requires JDK 21 and Maven 3.9+.
    mvn javafx:run      # run
    mvn test            # run the 90 unit tests
    installer\build.bat # build the Windows setup

## Team
Eylül Candan · Arda Karakaş · Ramazan Koç · Buse Güvenç · Eren Gündoğdu · Ali Veysel Avcı
