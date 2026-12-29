---
name: hiring-funnel-metrics
description: Measures a hiring process with clear definitions for time to hire, time to fill, stage pass-through rates, offer acceptance, source of hire, candidate experience and early quality of hire, and checks stage outcomes across groups for adverse impact with small-sample caution. Use when someone asks "what recruiting metrics should we track", "calculate time to hire", "build a hiring dashboard", "where are we losing candidates", "is our process biased", or "adverse impact ratio", "four-fifths rule", "recruiting KPIs" or "time to fill vs time to hire".
license: MIT
---

# Recruiting Metrics for Time to Hire, Funnel and Adverse Impact

A hiring process makes thousands of small decisions that nobody sees together. Metrics show where good candidates drop out, which stages take too long, which sources bring people who get hired and stay, and whether any group is passing at a much lower rate. They only help if every number has one written definition and the team reads them with the sample size in mind.

## Agree the definitions first

Different tools calculate the same named metric differently. Write the team's definitions down and use them every time.

| Metric | Definition to agree | Note |
| --- | --- | --- |
| Time to fill | Days from role approval (or posting) to offer accepted | Say which start point you use |
| Time to hire | Days from a candidate's first contact or application to their acceptance | Candidate-side speed |
| Stage pass-through | Candidates advanced from a stage / candidates who entered it | Exclude those still in progress; count withdrawals in the denominator but show them in their own column |
| Drop-out rate | Candidates who withdrew at a stage / candidates who entered it | Ask why they left |
| Offer acceptance | Offers accepted / offers made | Count verbal and written consistently |
| Source of hire | Where each hired person first came from | Define first touch or last touch |
| Interviews per hire | Total interviews held / hires | Cost of the process |
| Early quality of hire | Hiring manager rating against the scorecard at an agreed point, plus whether the person is still in post | Lagging and imperfect |

## Collecting the data

- Ask the user what system holds the data (an applicant tracking system, a spreadsheet) and export, at minimum: candidate ID, role, source, date of each stage entered, outcome at each stage, withdrawal reason, offer date, accept date.
- Remove names. Metrics need IDs, not identities.
- Check data quality first: candidates stuck in stages they clearly left, missing dates, roles closed without outcomes. Report how many rows had problems.

## Worked funnel example

All numbers are hypothetical.

```text
STAGE            ENTERED   ADVANCED   PASS RATE   WITHDREW
Applied            400        60        15%           -
Phone screen        60        30        50%           4
Work sample         30        12        40%           6  <- check
Final interview     12         3        25%           1
Offer                3         2        67%           -
```

Reading it:

- Six of thirty withdrew at the work sample. That is high compared with other stages. Look at the time box, the timing and the withdrawal reasons; the work-sample-assignment-design skill covers fixes.
- Offer acceptance of two in three on three offers is too small a sample to judge. Track it over several roles.
- A 15% pass at application may be fine, or may mean the ad attracts the wrong people. Compare against the knockout and rubric results.

## Checking for adverse impact

If the user has demographic data that candidates gave voluntarily and lawfully, compare stage pass rates by group. In the United States, federal guidelines describe a rule of thumb called the four-fifths rule: if a group's selection rate is less than 80% of the rate for the group with the highest rate, that may indicate adverse impact worth looking into. Other countries use different tests and laws. Ask the user where they hire and tell them to confirm the right approach with HR or counsel.

```text
impact_ratio = (pass rate of group A) / (pass rate of the highest group)
```

Hypothetical example: at the work sample stage, group A passed 8 of 20 (40%) and group B passed 12 of 20 (60%). Impact ratio = 40 / 60 = 0.67, below 0.8.

How to read it honestly:

- **Small numbers swing wildly.** With 20 people per group, one or two results move the ratio a lot. In the example, if group A had passed 10 of 20 instead of 8, the ratio would be 50 / 60 = 0.83 and the flag would disappear. Run this "move one or two people" test before reporting a flag, report the counts, not just the ratio, and look across several roles or a longer period before drawing conclusions.
- **Ratio and significance are different questions.** The ratio shows how large the gap is; a statistical test (for example Fisher's exact test for small counts) shows whether a gap that size could easily be chance. Report both, and ask an analyst or counsel which test the user's jurisdiction expects.
- **A low ratio is a question, not a verdict.** Look at the stage: is the task job-related, was the scoring blind, were adjustments offered, did the scoring guide favour one style?
- **A ratio above 0.8 does not prove fairness.** It is a screen, not a full test.
- **Never use demographic data to make decisions about individuals.** It is for checking the process in aggregate only, kept separate from hiring decisions.

## Reporting

A monthly or per-role report the team will read:

1. Open roles, days open, and stage counts for each.
2. The funnel table with pass rates and withdrawals.
3. Time to hire median, with the range. Medians resist one long outlier better than averages.
4. Offer acceptance and declined-offer reasons.
5. Source of hire next to the same sources' pass rates and early quality.
6. Adverse impact check, with counts and the small-sample caveat.
7. Three actions, each with an owner.

Choose a few numbers that lead to action. A dashboard of thirty metrics gets ignored.

## Limits

- Metrics show where to look, not why. Talk to candidates and interviewers.
- Fast is not good if quality drops. Read time and quality together.
- Keep reports free of names and of anything that could identify a person in a small group.
- Prepare the report for the user. Do not share it outside the people they name.
