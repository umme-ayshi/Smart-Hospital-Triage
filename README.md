# Smart Hospital Triage & Appointment System (Java Swing)

Packages: main, model, service, ui  (same layered structure as the Student Management project)

## Run (Eclipse)
1. New Java Project -> copy the 4 folders from `src/` into the project's `src`.
2. Run `main.Main`.

## Run (terminal)
    javac -d out $(find src -name "*.java")
    java -cp out main.Main

Data is auto-saved to `patients.csv` when you close the window and auto-loaded on start.
