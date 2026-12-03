# System design: repo, site and entry UI (draft)

*Drafted 2 December 2026, to go with PLAN.md v3. Nothing here is built yet.*

## What exists today

- **homestead-scholar (this repo) is public and is the database.** The site reads it
  from GitHub. The `/admin` pages write back to it through GitHub's API, one file per
  commit.
- **The portfolio's `/student` section is built around the old 17-module plan.** The
  module titles are hard-coded in `lib/student/curriculum.ts` and `schema.ts`. The
  transcript expects 17 modules, each scored 1–4 on five strands.
- **Admin today is five spreadsheet-style editors:** Transcript, Reading log, Builds,
  Sites, Data. Each one loads a whole YAML file, edits it as a grid, and saves it back.
  That's fine for occasional edits, but painful for a daily log on a phone.

## Principles

1. **Keep Git as the store.** Your record stays as plain files you own. The commit
   history doubles as a history of when you did what.
2. **Log once, reuse everywhere.** You log a study session once. Weekly hours, progress,
   the journal draft and what the public site shows are all built from that log.
3. **Every plan item has a stable ID**, for example `ma.prealg.u2` or
   `re.y1t1.potting-trial`. Log entries refer to these IDs, so progress can be
   counted without guessing from titles.
4. **The research rules are enforced by the system.** Once a study starts collecting
   data, its plan is frozen. Any changes after that get added as dated deviation notes.
5. **Your phone is the main way you log.** Big touch targets, few fields, sensible
   defaults.

---

## 1. Repo layout

```
plan/
  plan.yaml              the curriculum as data: strands, terms, items with IDs and sources
  README.md              what every file and field means (replaces the comments
                         that the admin currently wipes on save)
log/
  sessions/2027-01.yaml  one file per month; one entry per study session
  checkpoints.yaml       unit tests, course challenges, essays, certificates
journal/2027-W01.md      weekly entries: drafted from the session log, then edited by hand
studies/<slug>/          one folder per research study
  plan.md                written and frozen before data collection
  data.csv               the data
  data.md                what each column means, and its units
  analysis.ipynb         the analysis
  report.md              the published write-up
ledger/                  kept: books.yaml, builds.yaml, sites.yaml (with new fields)
maths-lab/               kept: notebooks, euler/
notes/                   kept: Obsidian vault
archive/2026/            the old modules/, progress.yaml, schedule and journals W31–W38
curriculum/              PLAN.md (the reasoning behind the plan) and this file
```

`PLAN.md` keeps the reasoning and the tables you read. `plan.yaml` is what the site
and the admin read. Once `plan.yaml` exists, PLAN.md's term tables point to it and
stop duplicating it.

## 2. The data

**Plan item** (in `plan.yaml`, under a term):

```yaml
- id: ma.prealg.u2
  strand: ma            # ma · co · re · bu · ph · life
  title: Patterns
  course: Khan Academy · Pre-algebra
  url: https://www.khanacademy.org/math/pre-algebra
  verified: 2026-12-02  # empty = not yet checked against the live source (○)
  week: 1               # planned week; empty for later terms
  done_when: unit_test  # unit_test · course_challenge · essay · built · report · certificate · read
```

**Session** (in `log/sessions/2027-01.yaml`):

```yaml
- date: 2027-01-05
  strand: ma
  items: [ma.prealg.u2]
  minutes: 120
  kind: study           # study · practical · build · reading · writing · data
  notes: Patterns done; the arithmetic-sequence word problems were slow.
  photos: []
```

**Checkpoint** (in `log/checkpoints.yaml`):

```yaml
- date: 2027-01-08
  item: ma.prealg.u2
  type: unit_test
  mark: 85              # percentage
  grade: ""             # A*–E, only for real A-level papers
  evidence: ""          # optional link
```

A plan item counts as finished once it has a checkpoint. Items that aren't marked
(a lesson, a repair, a book) get a checkpoint with no mark, from the Log form's
"Finished this item" switch.

**Datasets** get a `columns` list in `ledger/datasets.yaml`. The admin builds a data-entry
form from it. For example, the fuel log:

```yaml
- slug: fuel-log
  csv_path: studies/fuel-log/data.csv
  columns:
    - { name: date, type: date }
    - { name: odometer_km, type: number }
    - { name: litres, type: number }
    - { name: ksh, type: number }
    - { name: station, type: text }
```

**Studies** carry their status at the top of `plan.md`:

```yaml
status: planned        # planned → collecting → analysing → reported
plan_frozen: 2027-01-08   # set automatically on the first data entry
```

**Builds** (`ledger/builds.yaml`) gain these fields:
- `level`: build · prototype · design · know
- `thread`: furniture · repair · growing · energy · …
- `term`
- `hours`: added up from build sessions
- photos tagged by stage

**Books** gain these fields:
- `kind`: course · related · story
- `strand`
- `term`

## 3. Admin UI

The admin keeps the same login, inside `/admin` → Student. There's also a phone-sized
page at `/admin/log` that opens straight to the log form.

| Screen | What it does |
|---|---|
| **Log** (default) | Pick a strand (large buttons); pick the item (this term's items for that strand, this week's first); set minutes (one tap for 30, 60, 90 or 120); pick the kind; add notes and photos (camera upload, using the existing image upload). Optional: "I passed a checkpoint" opens the result field. One tap saves it. |
| **This week** | Hours per strand against the plan, this week's planned items and whether each is done, and a **Draft journal** button that writes the week's entry from your sessions for you to edit. |
| **Data** | A quick-add form for each dataset, built from its `columns` (for example, fuel log at the pump), plus a list of recent rows. |
| **Studies** | Create a study from the template; edit its plan until it's frozen; see its data, notebook link and report; move it through planned → collecting → analysing → reported. |
| **Checkpoints** | All of them, with add and edit. |
| **Plan** | Read-only view of the term, with items marked done or not. Edits to the plan itself happen in `plan.yaml`, with me or by hand. |
| **Reading, Builds, Sites** | The existing editors, updated for the new fields. |

The **Transcript** editor, built for 17 modules, is removed. A **Term review**
screen replaces it at the end of each term. It shows the checkpoints met and their
marks (filled in automatically), suggests a mark for each strand from them, which you
can adjust, shows the UK classification band, and has a reflection box.

**Robustness fixes included in this work:**
- Reading the repo's file list falls back to no token when the token fails, and
  logs the failure. (This is the bug that emptied Writing, Lab and Garden.)
- The admin shows a warning when the GitHub token is near its expiry date.
- An entry that changes several files (for example, a session plus a checkpoint)
  is saved as one commit, not several.
- Saving no longer wipes the explanatory comments in files: that explanation moves to
  `plan/README.md`.
- Empty template entries are hidden on the public site.

## 4. Public site (`/student`)

| Section | Change |
|---|---|
| Landing | "Now: Year 1 · Term 1 · Week 3", hours this week by strand, the latest checkpoints |
| Curriculum | Read from `plan.yaml`: the strands, the 12 terms, the current term in detail |
| **Progress** (replaces Transcript) | Progress through each course, checkpoints with marks, term marks with UK classification bands, outside benchmarks, hours by strand over time |
| **Research** (replaces Field) | Each study with its status, plan, chart and report; the iNaturalist log stays |
| Builds | Grouped by level and thread, with photos by stage and hours |
| Library | Grouped by kind: course texts, related books, stories |
| Writing, Lab, Garden | Kept: journal, essays, notebooks, Euler, notes |
| Homepage banner | "Currently studying: Year 1 · Term 1", in place of "Module 01" |

## 5. Build order

| Phase | When | What |
|---|---|---|
| **1** | By 18 Dec (Term 0) | Reorganise this repo; write `plan.yaml` for Terms 0–1 (outline for the rest); the robustness fixes; the Log, This week, Data and Checkpoints screens; the public Landing, Curriculum and Progress pages. *Done 3 Dec 2026.* |
| **2** | Term 1, by week 4 | Studies screen with the plan freeze; journal drafts; the public Research page. *Done 4 Dec 2026.* |
| **3** | Term 1, later | Builds and Reading updates; Term review. *Done 4 Dec 2026.* |

The work is done on a branch in each repo. You review it before anything is merged or
pushed, so the live site only changes when you say so.

---

## Decisions (2 December 2026)

1. **Public by default, with a private side.** Session notes stay public in the repo.
   The Log form has an optional **private note** box that saves to a Supabase table
   instead, visible only in the admin. Research data about other people (the household
   survey, for example) is also private: the raw responses go to Supabase, and only
   anonymised summaries go into the repo.
2. **British grading.** Every checkpoint records a percentage mark. Each term, every
   strand gets a mark, shown with the UK degree classification band:
   First 70+ · 2:1 60–69 · 2:2 50–59 · Third 40–49 · Fail below 40.
   Real A-level and Further Maths papers also show the A*–E grade from that paper's
   published grade boundaries. Philosophy essays are marked against AQA mark schemes,
   and builds against a written rubric, both converted to percentages.
3. **No offline logging.** The offline queue is dropped.
4. **The 2026 attempt is archived and kept off the site.** It moves to `archive/2026/`,
   and the site never reads that folder.
