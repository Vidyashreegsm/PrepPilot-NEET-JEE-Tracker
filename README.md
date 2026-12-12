# PrepPilot — NEET & JEE Study Tracker

A browser-based single-page study planner built with HTML, Tailwind CSS (CDN), and vanilla JavaScript.

## Run
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Click **Demo schedule** to generate a sample plan, or paste your own schedule and click **Generate Smart Study Plan**.

No backend or installation is required. Your plan and checkbox progress are stored in the browser's localStorage.

## Features
- Paste or upload a `.txt` / `.csv` coaching schedule.
- Generate a daily revision and practice checklist based on target date, daily hours, priority, and buffer days.
- Chapter weightage/difficulty guidance with manual difficulty overrides.
- Calendar and checklist/table views.
- Progress dashboard, mock-test completion count, and high-yield mastery count.
- Print / Save as PDF with print-specific A4 checklist styling.

## Important note about chapter tags
The built-in chapter map is a lightweight heuristic starter dataset, not an official NTA weightage table or a prediction of future papers. Exam trends change, and chapter-wise frequency varies by year and shift. Verify priorities against current official syllabi and recent papers. The planner uses your entered chapter names; use clear subject headings such as `Physics: ...`, `Chemistry: ...`, `Biology: ...`, and `Maths: ...`.
