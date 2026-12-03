# The data files and what every field means

The site at eddie-ezekiel.com/student reads these files from GitHub, and the admin
writes them back. You can also edit them by hand. Keep the field names as they are,
since the site looks for them.

Dates are always `YYYY-MM-DD`. Plan item IDs never change once they are in use,
because the log refers to them. If an item is renamed, keep its ID.

## plan/plan.yaml — the curriculum

| Section | What it holds |
|---|---|
| `strands` | `id`, `name` and weekly `hours`. IDs: `ma` maths, `bu` build, `co` computing, `re` research, `ph` philosophy, `life` life skills |
| `timetable` | Planned hours per strand for each weekday |
| `grading` | The UK degree classification bands, from a percentage mark |
| `courses` | Each course with its `units`. A unit has an `id` and a `title`, and optionally `done_when` and `url` |
| `terms` | Each term: `id` (such as `y1t1`), `name`, `start`, `end`, `focus`, `outline` (a line per strand), `reading`, `items` |
| `benchmarks` | Outside benchmarks and roughly when |

**A term item** either points at a course unit by `id` (its title and link come from the
course) or carries its own `strand` and `title`. Other fields:

| Field | Meaning |
|---|---|
| `week` | The planned week of the term: `3`, or a range `[5, 6]` |
| `done_when` | What finishes it: `unit_test` (the default for course units), `course_challenge`, `essay`, `built`, `report`, `certificate`, `read`, `done` |
| `note` | Extra detail |
| `practical`, `python` | The maths practical and the Python task that go with a maths unit |
| `level`, `thread` | For builds: `build`, `prototype`, `design` or `know`; and `furniture`, `repair`, `growing`, `water`, `energy`, `metal`, `animals`, `natural-building`, `vehicle` |
| `study` | For research items: the folder under `studies/` |
| `verified` | On a course: the date its titles and link were last checked against the live source. Empty means not yet checked |

## log/sessions/YYYY-MM.yaml — one entry per study session

```yaml
- date: 2027-01-05
  strand: ma          # the timetable hours this counts towards
  items: [ma.prealg.u2]
  minutes: 120
  kind: study         # study · practical · build · reading · writing · data
  notes: Patterns done; the arithmetic-sequence word problems were slow.
  photos: []          # image links
```

Notes here are public. Private notes go in the admin's private-note box, which saves
them to the site's database instead of this repo.

## log/checkpoints.yaml — what finishes a plan item

```yaml
- date: 2027-01-08
  item: ma.prealg.u2
  type: unit_test     # same values as done_when
  mark: 85            # percentage; leave out for things that are just done
  grade: ""           # A*–E, only for real A-level and Further Maths papers
  evidence: ""        # optional link
  notes: ""
```

A plan item counts as finished once it has a checkpoint.

## Marks and grades

Every marked checkpoint gets a percentage. Bands, as in UK degree classification:
First 70+ · 2:1 60–69 · 2:2 50–59 · Third 40–49 · Fail below 40. Real A-level papers
also record the A*–E grade from that paper's published grade boundaries. Essays are
marked against the AQA mark scheme and builds against a written rubric, both turned
into a percentage.

## log/reviews.yaml — the end-of-term review

```yaml
- term: y1t1
  date: 2027-03-12
  strands:
    ma: { mark: 72, suggested: 70.5, note: "Why this mark" }
  reflection: What went well, what didn't, what changes next term.
```

Written from the admin's Review screen. `suggested` is the mean of the term's marked
checkpoints; `mark` is the one you set. The public Progress page shows `mark` with
its band, and the suggestion (with an asterisk) until the review is saved.

## ledger/

- **books.yaml:** `title`, `author`, `isbn`, `kind` (`course` · `related` · `story`),
  `strand`, `term`, `status` (`to-read` · `reading` · `finished` · `reference`), `rating` (1–5),
  `started`, `finished`, `takeaways`.
- **builds.yaml:** `name`, `item` (its plan ID: Build sessions logged against it add up
  to the build's hours), `level`, `thread`, `term`, `site`, `materials`, `cost_kes`,
  `outcome` (`planned` · `in-progress` · `built` · `partial` · `failed`), `started`,
  `completed`, `lessons`, `images` (each with `image_url`, `caption`, `date_taken`, and
  `stage`: `design` · `materials` · `in progress` · `finished` · `in use`).
- **datasets.yaml:** `name`, `slug`, `unit`, `chart_type` (`line` · `bar`), `csv_path`,
  `site`, `description`, `columns` (each with `name` and `type`: `date`, `number` or
  `text`), `chart_series` (which numeric columns to chart; default all). The admin's
  quick-entry form is built from `columns`, in that order, and they must match the
  CSV's header row.
- **sites.yaml:** `name`, `slug`, `role`, `status` (`active` · `planned` · `inactive`),
  `region`, `description`, `lat`, `lng`.
- **software.yaml:** the software projects the course feeds into.

## studies/<slug>/

`plan.md`, `data.csv`, `data.md` (what each column means), `report.md`. The admin's
Studies screen creates these and keeps the rules below; editing by hand is fine if you
keep them too.

The top of `plan.md`:

```yaml
---
title: Potting-mix trial
status: planned          # planned · collecting · analysing · reported
plan_frozen: 2027-01-08  # set when collection starts, or by the first data row
notebook: https://…      # optional link to the analysis notebook
---
```

From `plan_frozen` on, the plan is not edited. Changes are added under its
**Deviations** note as `- **YYYY-MM-DD.** what changed and why`. A study's data is the
dataset in `ledger/datasets.yaml` whose `csv_path` is inside the study's folder.

## Other folders

`journal/` weekly entries, named by ISO week (`2027-W01.md`), drafted from the session
log in the admin's This week screen · `essays/` philosophy essays · `maths-lab/`
notebooks and Project Euler · `notes/` the Obsidian vault · `archive/2026/` the first
attempt, which the site does not read.
