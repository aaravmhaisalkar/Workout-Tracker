# Workout Logger

## Overview
A Python application that allows users to record, manage, and track their personal workout sessions through a graphical interface.

## Features
- **User Accounts:** Create accounts, sign in, and manage sessions using Supabase authentication.
- **Workout Tracking:** Record workout names, dates, and detailed notes for each training session.
- **Workout Management:** View, edit, and delete previously recorded workouts.
- **Database Integration:** Store and retrieve user-specific training data via Supabase.
- **Graphical Interface:** Built using Flet with dedicated pages for authentication, home dashboard, workout entry, workout history, and individual details.
- **Navigation System:** A centralized routing system connecting the application pages

## Why I Built This
I created this project to easily track my training sessions and monitor my fitness progress over time using a clean, custom graphical interface.

## How to Run Locally
1. Clone or fork this repository:
   ```bash
   git clone https://github.com/aaravmhaisalkar/Workout-Tracker
   ```
2. Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3. Configure your Supabase credentials in a .env file:
    ```bash
    URL=your_supabase_url
    KEY=your_supabase_key
    ```
4. Navigate to the project folder and run the application:
    ```bash
    python3 main.py
    ```

## Known Limitations / Unfinished Features
- **Data Entry:** Workouts must be entered manually, so accuracy depends on user input.
- **Analytics:** Limited to basic history logs and notes without advanced performance charts.