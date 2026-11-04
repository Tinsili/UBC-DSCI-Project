# Team working agreement: M3 and M4

**Team:** Bgroup09 Household Financial Well-Being Across Life Stages  
**Lab section:** L1B (Tuesday)  
**Present today:** Jiaming Bi, Ruihua Shen, Yixuan Huang, Frederick Song  
**Team lead:** Frederick Song  
**Scribe:** Frederick Song

## Part 1: How we give and receive feedback

**Reply channel:** WeChat group chat.

**Our feedback format:** Answer the request first.

**Proposed ground rules**

1. Answer each question in the author's feedback request before adding other comments.
2. Point to a specific mark, label, or view and say what you understood or found hard to read.
3. Respect the author's “I'm not looking for feedback on” list.

**Who reviews whom** (confirmed in the four feedback requests)

| Chapter | Author | Reviewer |
|---|---|---|
| 1 | Jiaming Bi | Frederick Song |
| 2 | Ruihua Shen | Jiaming Bi |
| 3 | Yixuan Huang | Ruihua Shen |
| 4 | Frederick Song | Yixuan Huang |

Each author records their questions in `m3/feedback-request-<firstname>.md`.

## Part 2: How our chapters fit together

### 1. Shared style

| Element | Proposed decision for Lab 9 |
|---|---|
| Categorical palette | Use Tableau 10. Keep category colours consistent when a category appears in two views. |
| Highlight color (one) | Orange (#F28E2B) proposed. Ruihua uses orange for the highest and lowest groups. Agree on how to distinguish these static highlights from an active selection. |
| Number and axis formatting | Use whole percentages on axis ticks (40%), one decimal for share labels (41.9%), and percentage points for gaps (28.1 pp). Use whole numbers for counts. |
| Title style | State the main finding in a sentence, using sentence case. |
| Interaction conventions | In the interactive dashboard, highlight the selected group and update the linked view. Clearing the selection restores the values for all groups eligible under the remaining filters. |

### 2. Chart-type diversity

| Chapter | Primary chart type / mark from M2 |
|---|---|
| 1 Jiaming | Line chart with labelled points for mortgage shares across ordered home-acquisition cohorts. |
| 2 Ruihua | Ordered horizontal bars for regular monthly saving shares by age group. |
| 3 Yixuan | M2 describes bars and a connecting line. The feedback request describes points and connecting segments. Confirm the primary mark with Yixuan. |
| 4 Frederick | Paired-dot chart. Each age group has two dots for the IRA/Keogh ownership groups and a labelled segment showing the gap. |

**Repeated marks:** If chapter 3 retains bars, both chapters 2 and 3 use them. Chapter 2 compares six age groups. Chapter 3 compares saving groups and connects the never-saving and regular-saving groups. Confirm after Yixuan identifies the primary mark.

### 3. Bridge check

| Member | Bridges to | Bridge attribute or subgroup | Same name, categories and filtering in dashboard data? | If no: new bridge and why |
|---|---|---|---|---|
| Jiaming Bi | Ch. 2 Ruihua | Age group (X14). Select an age group to filter mortgage shares by acquisition cohort. | Pending: match Ruihua's six age bands, including the 18–34 label. | Pending check |
| Ruihua Shen | Ch. 3 Yixuan | Spending-above-income status (X7510). Filter both saving views by spending status. | Pending: compare status labels and recoding with Yixuan. | Pending check |
| Yixuan Huang | Ch. 4 Frederick | IRA/Keogh ownership (X3601). Filter both spending-dashboard views by ownership. | Pending: match Frederick's coding (1 = owner, 5 = non-owner). | Pending check |
| Frederick Song | Ch. 1 Jiaming | Home-acquisition cohort (X720). Compare low retirement-income ratings across cohorts for families with a recorded acquisition year and positive home value. | Pending: match Jiaming's cohort boundaries and labels, exclude X720 = 0, and apply the positive-home-value filter. | Pending check |

### 4. Team summary notebook

- **Drafts `summary.ipynb`:** Ruihua Shen.
- **Collects one chart image per chapter:** Jiaming Bi. Each author supplies their chapter PNG.
- **Summary draft ready by (proposed):** Thursday, Nov 12 at noon, Vancouver time.

### 5. Team timeline

Draft and feedback deadlines are confirmed in all four requests. Summary dates are proposed. All times are Vancouver time.

| Date and time | What | Who |
|---|---|---|
| Fri, Nov 6, noon | Send chapter draft and feedback request to reviewer. | Everyone |
| Mon, Nov 9, 6 pm | Return written feedback in the WeChat group chat. | Everyone |
| Thu, Nov 12, 6 pm | Check the summary against all four chapters and flag any caption or figure that needs updating. | Yixuan Huang |
| Fri, Nov 13, 6 pm | M3 due. | Everyone |

**Away over break, and when:** Each member to confirm before the team adopts the dates above.

### 6. Pipeline status

Each author should run their own chapter notebook and replace “Unverified” with yes, partly, or no based on the output.

| Member | Renders | Saves JSON + PNG | Exports to HTML | Blocker, if any |
|---|---|---|---|---|
| Jiaming Bi | Unverified | Unverified | Unverified | To confirm |
| Ruihua Shen | Unverified | Unverified | Unverified | To confirm |
| Yixuan Huang | Unverified | Unverified | Unverified | To confirm |
| Frederick Song | Unverified | Unverified | Unverified | To confirm |
