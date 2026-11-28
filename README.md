# PrFactory Pro — Smart Gym Workout Planner & Fitness Tracker

**PrFactory Pro** (`com.rocky7788.prfactory`) is a mobile-first gym workout planner and fitness tracking Android application built with HTML5, Tailwind CSS, JavaScript, and Capacitor. It helps lifters calibrate daily nutrition targets, generate equipment-filtered workouts, track sets, reps, and personal records (PRs), and manage offline exercise demonstrations.

---

## Features

- **Athlete Profile Calibration:** Calculates personalized daily calorie, protein, and training volume targets from user metrics (gender, age, height, current weight, and target weight).
- **Smart Workout Generator & Equipment Filtering:** Supports a visual 24-machine gym equipment checklist to tailor workouts to available equipment.
- **Set, Rep & PR Tracking:** Logs workout sessions, tracks personal records, and monitors body weight, morning cycling, and daily protein intake.
- **Offline Exercise Library & Demo GIFs:** Powered by local `exercises.json` and `gif_manifest.json` datasets with custom exercise ID overrides for machine-specific movement accuracy.
- **Data Portability:** Built-in JSON export and import for local backup and restore without external backend dependencies.

---

## Tech Stack

- **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
- **Mobile Runtime & Wrapper:** Capacitor (`@capacitor/android`)
- **Native Build & Tooling:** Android Studio, Gradle (Java)

---

## Project Structure

```text
workout/
├── www/
│   ├── index.html          # Main application UI and logic
│   └── data/               # exercises.json and gif_manifest.json datasets
├── android/                # Native Android project (com.rocky7788.prfactory)
├── capacitor.config.json   # Capacitor configuration
└── package.json            # Project dependencies and scripts
