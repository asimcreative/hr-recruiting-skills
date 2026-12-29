---
name: job-ad-bias-review
description: Reviews a job ad or application form line by line for wording and requirements that shut out qualified people, such as inflated requirements, age or gender coded words, needless physical or language demands, salary history questions and inaccessible application steps, and suggests fixes. Use when someone asks to "check this job ad for bias", "make our posting inclusive", "is this JD discriminatory", "gender-neutral job ad", "inclusive job description", "remove biased language", or wants a second look before publishing.
license: MIT
---

# Job Ad Bias Review and Inclusive Wording Check

An ad can turn away strong candidates without anyone meaning it to. A requirement nobody checks, a phrase that sounds like it wants a young man, an application form that only works with a mouse: each one shrinks the pool before the process has even begun. This skill reviews the text and the application route and returns specific edits with a reason for each. It is a writing review, not a legal opinion.

## What to ask first

- The country, and the state or region, where the role is based and where candidates may live. Protected characteristics and advertising rules differ by place.
- The ad text, the application form questions, and any screening questions or tests set up in the applicant tracking system.
- The role scorecard, so requirements can be checked against what the job really needs.
- Whether any requirement comes from law or a licensing body (a driving licence for a driving job, a professional registration).

## Review pass one: requirements

For each requirement, ask whether it is needed on day one, whether the process will test it, and whether an equally able person could lack it.

- **Years of experience.** Ranges like "3 to 5 years" can exclude older people and fast learners at the same time. Suggest the ability instead.
- **Degrees.** Flag any degree not required by law or licensing. Suggest "or equivalent experience".
- **"Native speaker".** This describes origin, not skill. Replace with the level of language ability the job uses, such as "write clear customer emails in English".
- **Physical demands.** Keep only real, essential tasks with a measure ("lift boxes up to a stated weight", "stand for most of a shift"). Remove "must be able-bodied" style lines entirely.
- **Driving licence or own car.** Keep only if the job is driving or travel without public transport options.
- **Unexplained availability.** "Must be available at all times" excludes carers. State real hours, on-call rotas and overtime.
- **Graduation year or "recent graduate".** Can signal age. Say "early career" and describe the support offered, if that is the intent, and check local rules.

## Review pass two: wording

Look for words that describe who the person is rather than what they do. Research on gender-coded wording in job ads exists, but word lists vary in quality; use them as prompts, not as rules.

| Pattern | Example | Why it hurts | Suggested direction |
| --- | --- | --- | --- |
| Youth coded | "young, energetic team", "digital native" | Signals age preference | Describe the pace or tools of the work |
| Aggressive or heroic | "rockstar", "ninja", "crush targets" | Many qualified people do not see themselves in it | Describe the result expected |
| Family status | "no other commitments", "can relocate anytime" | Excludes carers | State the real travel or hours |
| Origin or appearance | "local candidates only", "well presented" | Can stand in for nationality or other protected traits | State the legal work requirement or dress code for safety reasons |
| Gendered pronouns or titles | "he will", "salesman", "chairman" | Signals who is expected | Use "you" or neutral titles |
| Culture fit | "must be a culture fit" | Undefined, invites bias | Name the behaviour, such as "shares work early for feedback" |

Do not strip all warmth from the ad. The goal is concrete, welcoming text, not bland text.

## Review pass three: the application route

- Can the form be completed with a keyboard only and with a screen reader? Ask the user to test it or to ask their vendor.
- Is there a stated way to request adjustments, and a named contact who answers?
- Does the form ask for anything not needed at this stage: date of birth, photo, marital status, nationality beyond a right-to-work question, full address? Many places restrict collecting some of these; at minimum, remove what is not needed yet.
- Does the form ask for current or past salary? Flag it. Some places ban the question; it also repeats old pay gaps.
- Are knockout questions true legal or job requirements? A knockout on "years with tool X" can reject capable people automatically.
- Is any automated scoring or ranking of applications used? Several places now regulate automated hiring tools, including notice or audit duties. Tell the user to check the rules where they hire.

## Output format

Return a table the user can act on:

```text
LINE / FIELD             ISSUE                          SUGGESTED EDIT
"7+ years in sales"      Inflated, may exclude by age   "You have sold to business customers and can show results"
"Native English"         Origin, not ability            "You write clear, correct English for customer emails"
Form: date of birth      Not needed at this stage       Remove; collect at offer if law requires it
```

Then give the full revised ad with edits applied, and a short list of items that need a legal or HR check in the user's country.

## Limits to state

- Wording changes help, but they do not make a biased process fair. Point the user to the fair-hiring-audit skill for the stages after the ad.
- Laws on protected characteristics, pay transparency and automated tools change. Tell the user to confirm with their HR or employment lawyer for the places they hire.
- Do not edit a live posting yourself. Hand the revised text to the user for approval.
