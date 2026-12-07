10K + Strength
A lightweight, mobile-first strength and progressive overload tracker designed for two 60-minute sessions per week alongside 10K running, adaptable to standard or hotel gyms, and hosted as a static web page via GitHub Pages.
> **Disclaimer:** This project and the accompanying notes are for general fitness and movement support only—not medical, physical therapy, or clinical advice. Stop any exercise that causes sharp pain, joint pinching, instability, or worsening soreness, and consult a qualified clinician or physiotherapist as needed.
---
Training Overview
Schedule: 2 sessions per week (~60 minutes each, including warm-up and rest), ideally paired with easy run days and kept separate from hard speed sessions or long runs.
Structure: 3 exercises per session, 3 working sets per exercise using a shared weight and per-set rep tracking.
8–12 Rep Double Progression: Start with a weight you can perform for 8 reps per set with clean form (keeping ~1–2 reps in reserve). Build reps up across sessions until you hit 12 reps, then increase the weight and return toward 8 reps.
Grip & Lower-Leg Support: Includes loaded carry / grip work and controlled wall tibialis raises to support running resilience and everyday strength.
Session Split
Day 1: Squat, Push & Carry
Goblet Squat (3 sets × 8–12 reps)
Dumbbell Bench Press (3 sets × 8–12 reps)
Farmer Carry & Grip Hold (3 sets × 8–12 reps or timed/controlled sets)
Day 2: Hinge, Pull & Shins
Dumbbell Romanian Deadlift (3 sets × 8–12 reps)
One-Arm Dumbbell Row & Pull (3 sets × 8–12 reps)
Wall Tibialis Raise (3 sets × 8–12 reps)
Each exercise card includes a Hotel swap toggle with practical equipment substitutions when traveling or when specific machines are unavailable.
---
Web App Features
Day 1 / Day 2 Switcher: Quickly toggle between the two training days.
Date Picker: Select the workout date before logging a session.
Per-Set `+` / `−` Rep Steppers & Shared Weight: Adjust reps for Set 1, Set 2, and Set 3 with `+` and `−` buttons or direct numeric entry, paired with a single shared weight input per exercise.
Last-Session Pre-Population: Saves your latest reps and weight in `localStorage` so the next session starts pre-populated from your prior numbers.
Auto-Start Rest Timer: Counts down automatically when you log a set (defaulting to 75 seconds, with quick `60s` and `90s` buttons, a `Clear` button, and a completion chime).
4-Week Progress Graph: Calculates total weight moved ($\sum \text{reps} \times \text{weight}$) across sets and displays recent logged sessions alongside your live total.
Undo Last & Reset: Two-tap safety controls to undo the last logged session or reset the active day.
---
Hosting & Updating on GitHub Pages
Keep the app code in a single file named `index.html` at the root of your GitHub repository (for example, `Gym-Tracker`).
In your GitHub repository on the web, go to Settings → Pages, select Deploy from a branch, choose your main branch and `/ (root)` folder, and save.
Open your published `https://<username>.github.io/<repo-name>/` URL in Safari on your iPhone, then tap Share → Add to Home Screen to launch it like a Home Screen web app.
To update the app later, replace the contents of `index.html` (or delete and re-upload `index.html`), commit the changes, and allow 1–2 minutes for GitHub Pages to refresh.
