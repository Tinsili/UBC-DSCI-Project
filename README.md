# Bgroup09: Household Financial Well-Being Across Life Stages

DSCI 320, 2026W1 · Lab section: L1B

## Team

| Member | GitHub username | Chapter | Analytic question | M1 feasibility rating |
|---|---|---|---|---|
| Jiaming Bi | [username] | 1 | Among families with a recorded current-home acquisition year and positive home value, how does the share with an outstanding first-mortgage balance vary across home-acquisition cohorts? | Feasible with caveat |
| Ruihua Shen | [username] | 2 | How does the share of families reporting regular monthly saving vary by reference-person age group? | Feasible |
| Yixuan Huang | [username] | 3 | How does the share of families reporting spending above income vary by regular monthly saving behaviour? | Feasible |
| Frederick Song | [username] | 4 | How does the share rating retirement income as low (1 or 2 out of 5) vary by reference-person age group and IRA/Keogh account ownership? | Feasible with caveat |

Add or delete rows so there is one per member. Chapter numbers set the order of your chapters, and your file names use them (for example, `m3/chapter2.ipynb`).

## Dataset

- **Name:** 2022 Survey of Consumer Finances (SCF), Full Public Data Set — Main Survey Data
- **Source:** https://www.federalreserve.gov/econres/scf_2022.htm
- **Licence:** Public domain. Source attribution to the Federal Reserve Board is requested. See https://www.federalreserve.gov/disclaimer.htm.

The full details go in `data/README.md`.

## Story question

How do saving behaviour, spending above income, mortgage exposure, and perceived retirement-income adequacy vary across U.S. families?

Our audience is nonprofit financial educators who support U.S. adults and understand basic saving, borrowing, and retirement concepts, but are unfamiliar with SCF survey variables and weights. The chapters provide descriptive comparisons that can inform educational examples and further discussion.

Each chapter addresses a question from our M1 ranked feasibility list, with its rating recorded in the team table above.

---

## Where things go

| Folder | What goes in it | Milestone |
|---|---|---|
| `data/` | Your dataset, and `data/README.md` describing it | M1 onward |
| `m1/` | Your M1 notebook and Sweetviz report | M1 |
| `m2/sketches/` | Every member's sketches | M2 |
| `m3/` | Each member's chapter notebook and the team's summary notebook | M3 |
| `charts/` | Every chart you export, as JSON and PNG | M3 onward |
| `images/` | Your team infographic and any other images | M3 onward |

The files you submit for grading (PDFs for M1, M2 and M5; HTML exports for M3) go to **Gradescope**. This repo is where your work lives, and TAs come here for the detail behind a submission.

The files for your website will be added later in the term, with their own instructions.

## Rules for every file in this repo

- **Don't use Git LFS.** GitHub Pages won't serve files stored with Git LFS, so charts stored that way won't draw on your website.
- **Keep files small.** GitHub warns about files over 50 MB and refuses files over 100 MB. Keep each chart's JSON file under 80 MB.
- **Edit your own files.** Each member works in their own chapter files, which avoids merge conflicts.
- **Pull before you push.** Run `git pull` before you start work and before you push.
