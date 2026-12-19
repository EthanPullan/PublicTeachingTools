# Public Teaching Tools

Small, single-file classroom tools for teachers — each one runs in your browser,
works offline, and can be downloaded on its own.

### ▶︎ [Open the site](https://ethanpullan.github.io/PublicTeachingTools/)

<https://ethanpullan.github.io/PublicTeachingTools/>

## Tools

| Tool | What it does |
| --- | --- |
| [EAL Benchmark PDF Template](https://ethanpullan.github.io/PublicTeachingTools/tools/eal-benchmark/) | Fill in a Div 2/3 EAL annotation benchmark on screen, then download a PDF whose file name you build yourself by dragging the parts you want into order. Keep a class list of names and ASNs (typed or pasted from a spreadsheet) and pick a student to fill them in, with a tick once their benchmark is downloaded. Load a scanned PDF of the class's work, click the pages for this student and save them as their own PDF, or combined with the benchmark in one file |
| [Graph Paper](https://ethanpullan.github.io/PublicTeachingTools/tools/graph-paper/) | Blank graph paper to print — square, dot, cross, isometric, hexagon, polar, log and lined paper, coordinate planes and number lines — on any paper size, then print it or download a true-size PDF, SVG or PNG |
| [Class Schedule](https://ethanpullan.github.io/PublicTeachingTools/tools/class-schedule/) | A printable timetable: one or more grids of days and periods, with breaks and lunch across the full width and each class in its own colour. Print it, save it as a PDF, or share it as a file or link |
| [Time Counter](https://ethanpullan.github.io/PublicTeachingTools/tools/time-counter/) | Plan and record a school year of work time and see how it tracks against the instructional and assignable time limits. Set up the calendar, bell times, timetable and duties once (or have an AI write a setup file from your answers), then record each week's changes on a week grid and confirm weeks as they finish. A dashboard, charts, a year summary, a week sheet and a change log show where the year stands. Everything is saved in one TimeTracker.pdf report that opens again in the tool, and the school setup can be shared with colleagues |
| [Balancing Equations](https://ethanpullan.github.io/PublicTeachingTools/tools/balancing-equations/) | Practise balancing chemical equations: change the coefficients with + and − and watch the molecules and the atom count on each side. A teacher picks a set (easy, medium, hard or a mix, or types their own) and shares one link; students get feedback when they check, including "balanced but not in lowest terms" |
| [Ionic Compounds](https://ethanpullan.github.io/PublicTeachingTools/tools/ionic-compounds/) | Practise ionic formulas and names: pick a cation and an anion, add ions until the charge meter reads zero, and (for naming questions) type the name. Covers simple, multivalent (Roman numeral) and polyatomic compounds. A teacher picks the kinds and shares one link; feedback says which part is wrong without giving the answer away |
| [Report Card Redactor](https://ethanpullan.github.io/PublicTeachingTools/tools/report-card-redactor/) | Strip student names, ID numbers and other identifying details out of exported HTML report cards. Build a redaction list (auto-detects students and teachers), blank ID-length numbers, preview original vs. redacted, then download or copy a clean copy |

### Other sites

The home page also links to two separate sites.

| Site | What it does |
| --- | --- |
| [E-Marking](https://ethanpullan.github.io/E-Marking/) | Report card comments |
| [Prime Questions](https://ethanpullan.github.io/PrimeQuestions/) | Question banks: multiple choice, true / false, numeric, short answer and matching |

## About

- **One file per tool.** Inline CSS/JS, no CDNs, no web fonts, no network — open
  the `index.html` by double-click and it just works, online or off.
  The one outside library: Time Counter inlines the minified
  [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT) to write its PDF report. Still one file, still offline.
- **Nothing leaves your device.** What a tool remembers stays in your browser, and every
  PDF is built and downloaded locally — there is no upload, no account and no server.
  A shared link (Class Schedule, Balancing Equations, Ionic Compounds) carries its
  settings in the link itself.
- **Static site.** Served straight from the repo root with GitHub Pages.
- **Design system.** Shared tokens and components live in the
  [Teaching Tools style guide](https://github.com/EthanPullan/TeachingTools/blob/main/STYLE_GUIDE.md),
  referenced rather than copied — see [`STYLE_GUIDE.md`](STYLE_GUIDE.md).
- **Upstream.** This is the public subset of
  [`EthanPullan/TeachingTools`](https://github.com/EthanPullan/TeachingTools),
  which carries the full set of tools.
