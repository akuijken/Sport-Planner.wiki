# Sport Planner Wiki

## Overview

Sport Planner is a web-based training management application built with **React** and **Tailwind CSS**. It allows athletes to plan, track, and analyze their multi-sport training schedules.

---

## Key Features

### 🗓️ Multi-View Planning
- **Planner View** – An 8-week grid view showing all training days organized by week
- **Monthly View** – Calendar-style overview of an entire month with training summaries
- **Inputs View** – Configure personal fitness thresholds and exercise databases

### 🏋️ Supported Training Types
| Type | Sub-types |
|------|-----------|
| **Gym** | Full body strength, Upper/Lower body, Push/Pull/Legs, Strength-speed |
| **Running** | Recovery, Easy, Tempo, Threshold, VO2max, Sprint intervals, Long run, Race |
| **Cycling** | Recovery, Endurance, Tempo, Threshold, VO2max, Sprint intervals, Long ride |
| **Football** | Training, Match |
| **Rest** | Active Recovery, Full Rest, Stretching, Massage |
| **Other** | Padel, Walking, Swimming, Yoga, Pilates, Hiking, Tennis |

### 📊 Weekly Statistics
- Automatic calculation of running/cycling distance and time
- Session counts per sport type
- Week periodization labels (Week 1-4, Deload, Peak, Hypertrophy, etc.)

### ✨ Core Functionality
- **Dual Sessions per Day** – Morning and Evening training slots
- **Drag & Drop** – Move or swap training sessions between days
- **Copy & Paste** – Duplicate workouts across the schedule
- **CNS Fatigue Tracking** – Rate daily fatigue levels (1-5 scale)
- **Daily Notes** – Add custom notes to any day
- **Status Tracking** – Mark days as Completed, Missed, or Neutral

### 💾 Data Management
- **Local Storage** – All data persists in browser storage
- **Backup/Restore** – Export and import data as JSON files
- **Exercise Database** – Custom exercise library that grows as you add workouts

---

## Application Structure

```
Sport-Planner/
├── index.html          # Main entry point
├── js/
│   ├── app.js          # Main App component
│   ├── constants.js    # Training types, subtypes, colors
│   ├── utils.js        # Helper functions (dates, calculations)
│   ├── icons.js        # Icon components
│   └── components/
│       ├── dayCard.js       # Individual day card component
│       ├── monthlyView.js   # Monthly calendar view
│       ├── inputScreens.js  # Fitness data input forms
│       ├── modals.js        # Training edit modals
│       ├── sessions.js      # Session slot components
│       └── selectors.js     # Dropdown/selector components
```

---

## Pages / Screens

| Screen | Description |
|--------|-------------|
| **Planner** | Main 8-week training grid with day cards |
| **Monthly** | Calendar view with monthly totals and breakdown |
| **Inputs** | Personal thresholds for Running, Cycling, Gym PRs, and Exercise DB |

---

## Data Storage Keys

| Key | Purpose |
|-----|---------|
| `workout_db_v1` | All training sessions keyed by date |
| `fitness_data_v1` | Personal thresholds (LT1, LT2, VO2max) and gym PRs |
| `week_metadata_v1` | Week-level periodization phases |

---

## Technology Stack

- **React 18** – UI framework (loaded via CDN)
- **Tailwind CSS** – Utility-first styling
- **Babel** – JSX transpilation in browser
- **LocalStorage** – Client-side persistence

---

## Quick Start

1. Open `index.html` in a modern web browser
2. Select a start date for your 8-week planning period
3. Click on any day's Morning/Evening slot to add training
4. Use the Inputs tab to set your personal fitness thresholds
5. Back up your data regularly using the Backup button

## Debugging and Developping

To run the html file when debugging and developing, run: `python -m http.server 8000` in the terminal.
Then in chrome, go to [http.server 8000](http://localhost:8000) to see the web application

---

