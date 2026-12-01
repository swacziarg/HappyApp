# HappyApp

HappyApp turns Garmin exports into a daily mood estimate and shows which signals shaped it. Upload sleep, heart-rate variability, stress, and activity data, then compare the estimates with your own mood check-ins.

[Open HappyApp](https://swacziarg.github.io/HappyApp/#/login)

## How it works

The FastAPI backend normalizes Garmin ZIP or JSON exports and compares daily readings with each user's baseline. A rule-based model estimates mood on a 1–5 scale. The React dashboard shows the inputs behind the estimate and how it changes over time.

The app uses Supabase for authentication and Postgres storage, with row-level security. The frontend is hosted on GitHub Pages and the API on Render.
