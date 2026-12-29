---
name: role-intake-scorecard
description: Runs the intake conversation with a hiring manager and turns it into a role scorecard with the outcomes for the first year, the few skills that predict them, must-haves versus nice-to-haves, and the evidence each interview stage will collect. Use when someone says "we need to hire a ...", "help me prepare a hiring kickoff", "what should we look for in this role", "build a scorecard", or before any job ad is written.
license: MIT
---

# Role Intake Meeting and Hiring Scorecard

Most bad hires start before the first candidate applies. The manager has a vague picture, the recruiter guesses, and each interviewer tests something different. This skill fixes that by agreeing, in writing, what the person must achieve and how the team will know a candidate can do it. Every later step (the ad, the screen, the interviews, the decision) reads from this one page.

## Before the meeting

Collect what already exists so the meeting is spent on decisions, not on facts.

- Why the role is open: new headcount, a replacement, or a split of an overloaded job. A replacement invites copying the last person; ask whether the job should change.
- The budget the role is approved at, and who approved it. If no range is approved yet, flag it now; the salary-range-builder skill can help.
- The team, who the person reports to, and who they will work with every week.
- Location, working pattern (on site, hybrid, remote) and any country or time zone limits for where the person can be employed.
- The target start date and what happens to the work if the seat stays empty.

## Questions for the hiring manager

Ask these in order. Push for concrete answers; "a self-starter" is not an answer.

1. Picture the person one year from now doing this job well. What have they delivered? Get two to four outcomes with a measure or an example.
2. What will they do in the first 90 days?
3. What is hard about this job? Where did the last person, or the team, struggle?
4. Which decisions will they make alone, and which will they bring to you?
5. Which skills are needed on day one, and which can be learned in the first months with support?
6. What would make you reject a candidate who looks strong on paper?
7. Who else must agree to the hire, and who makes the final call?

## Separating must-haves from wishes

Managers list ten requirements; usually two or three truly decide success. For each item on the list, ask: "If a candidate had everything else but not this, would you still hire them?" If yes, it is a nice-to-have.

Watch these common inflations:

- **Years of experience.** A number of years is a weak stand-in for skill. Replace it with what the person must be able to do. Some places treat age-linked wording as a discrimination risk; see the job-ad-bias-review skill.
- **Degree requirements.** Keep a degree only where law or a licensing body requires it, or where the manager can name what the degree proves that nothing else would. Otherwise write "or equivalent experience".
- **A specific tool.** If a capable person could learn the tool in a few weeks, it is a nice-to-have.
- **Culture fit.** Ask what behaviour the manager means. Write that behaviour down instead ("gives direct feedback in code review"). "Fit" without a definition becomes a door for bias.

## The scorecard

Fill this in and send it to the manager to confirm before anything goes public.

```text
ROLE: [title]                    LEVEL: [band or grade]
REPORTS TO: [name/role]          LOCATION AND PATTERN: [..]
APPROVED RANGE: [min - max, currency]   TARGET START: [date]

MISSION (one sentence): why this role exists.

OUTCOMES FOR YEAR ONE
1. [outcome + how it is measured]
2. ...

COMPETENCIES (3 to 6)       MUST/NICE   WHERE WE ASSESS IT
- [skill or behaviour]      Must        Work sample, interview 2
- ...

KNOCKOUT CRITERIA (legal requirements only, e.g. a licence, right to work)
- ...

DECISION: who interviews, who decides, how ties are broken.
```

Each competency needs a short definition and one line on what "strong" looks like. Without it, two interviewers rate the same answer differently. The structured-interview-builder skill turns these lines into questions and rating anchors.

## Mapping evidence to stages

Each competency should be assessed at least once and ideally twice, by different people and methods. No stage should try to assess everything.

| Stage | Good for | Weak for |
| --- | --- | --- |
| Application review | Hard requirements, relevant work | Soft skills, potential |
| Phone screen | Logistics, motivation, pay fit | Deep skill |
| Work sample | Job skill on a real-looking task | Teamwork over time |
| Structured interview | Past behaviour, judgement | Hands-on skill |
| References | Confirming patterns already seen | Finding new information |

If a stage assesses nothing on the scorecard, cut it. Every extra round costs candidates time and loses some of the best ones to faster offers.

## Checks before you finish

- Every outcome can be observed or measured.
- Must-haves are three to five, not ten.
- Each competency has a definition, a "strong" line and a stage.
- Knockout criteria are true legal or job requirements, applied to everyone.
- The approved range is written down.
- The manager has confirmed the scorecard in writing. Do not post an ad or contact candidates until they have; ask the user before sending the scorecard to anyone on their behalf.
