# Mitch & Mason Fitness

A mobile-first home training and meal schedule app for two people.

- **Train:** 3×5 dumbbell workouts (A/B), rest timer, suggested weight increases, personal records.
- **Meals:** daily schedule with times, what to cook, how much to serve each person and simple steps. No weighing or calorie counting.
- **Progress:** strength graphs, walks, body weight (Mitch), sleep and recovery, weekly summary.

## How it works

- A single static page (`index.html`) hosted on GitHub Pages.
- Data is stored in Supabase (`docs` table) and protected by row-level security: each signed-in account can only read and write its own rows.
- The publishable key in `index.html` is meant to be public. Never commit the service-role key.

## Hosting

Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch **main**, folder **/ (root)**.
