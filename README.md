<p align="center">
  <img src="DLSUDCALC-LOGO.png" alt="DLSU-D GPA Calculator logo" width="96">
</p>

<h1 align="center">DLSU-D GPA Calculator</h1>

<p align="center">
  A responsive web app for De La Salle University–Dasmariñas students to compute their term GPA,
  track Latin honors and plan the grades they need to hit a target CGPA.
</p>

---

## Features

- **Two ways to enter grades:** pick the final grade (4.00–0.00) directly, or enter midterm and final percentages and the app converts them using DLSU-D's grading scale.
- **Live GPA:** the unit-weighted GPA updates as you type, with each subject's grade equivalent and grade points.
- **Latin honors tracking:** shows whether your GPA is in the Cum Laude, Magna Cum Laude or Summa Cum Laude range, and how far you are from the next level.
- **CGPA planner:** enter your record as a total (current CGPA and units earned) or **term by term** (each past term's GPA and units), see your projected CGPA after this term, then set a target to find the average you need across your remaining units.
- **Load a program into the planner:** in term-by-term mode, pick a program to fill in every term and its units, so you only type each term's GPA.
- **Preloaded curricula:** BSIT · Web Development subjects, organized by year and semester.
- **Paste import:** paste a subject list (for example, copied from the student portal) and it is read into subjects and units automatically.
- **Saved subject sets:** save your own subject lists and load them again later.
- **Saves automatically:** your data is kept in the browser with `localStorage`, so it is still there after a refresh.
- **Light and dark themes,** with a layout that works on phones.

## Grading scale

| Grade | Percentage   | Grade | Percentage   |
|------:|--------------|------:|--------------|
| 4.00  | 98–100       | 2.25  | 77–79.99     |
| 3.75  | 95–97.99     | 2.00  | 74–76.99     |
| 3.50  | 92–94.99     | 1.75  | 71–73.99     |
| 3.25  | 89–91.99     | 1.50  | 68–70.99     |
| 3.00  | 86–88.99     | 1.25  | 64–67.99     |
| 2.75  | 83–85.99     | 1.00  | 60–63.99     |
| 2.50  | 80–82.99     | 0.00  | Below 60     |

**Latin honors:** Summa Cum Laude 3.76+, Magna Cum Laude 3.51+, Cum Laude 3.26+.

## Built with

- HTML
- CSS
- JavaScript (no frameworks or build tools)

## Running it

No installation needed. Clone the repo and open `index.html` in your browser:

```bash
git clone https://github.com/magpale-chloe/DLSUD-GPA-Calculator.git
cd DLSUD-GPA-Calculator
```

## Adding a program

Curricula live in the `PROGRAMS` array at the top of [`script.js`](script.js). To add a program, add an entry in this shape:

```js
{
  name: "Program name",
  terms: [
    { short: "1·1", label: "1st Year · 1st Sem", subjects: [["CODE", "Subject title", 3], /* ... */] },
  ],
}
```

A new program shows up in **Load subjects** and in the planner's **Load program** menu. The planner adds up each term's subject units for you.

## Disclaimer

This is an unofficial student project and is not affiliated with De La Salle University–Dasmariñas. Always check your official grades with the university.
