# HR and Recruiting Skills: 16 agent skills for hr and recruiting: job descriptions, resume screening, structured interviews, offer letters and onboarding plans

**HR and Recruiting Skills is a free, open-source collection of 16 agent skills for HR and recruiting: writing job descriptions, screening resumes, structured interview questions, take-home tests, reference checks, offer letters, rejection emails, recruiting metrics and 30-60-90 day onboarding plans. Each skill is a SKILL.md file that teaches an AI agent the order of work, the traps and the fair hiring checks for one recruiting task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/hr-recruiting-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/hr-recruiting-skills/actions/workflows/ci.yml) [![Skills: 16](https://img.shields.io/badge/skills-16-0c6b4e.svg)](#all-16-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/hr-recruiting-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills help with hiring process and writing. They are not legal advice. Employment, equality, pay transparency and data protection law differ by country and change over time; check official sources and confirm offers, contracts and legal questions with HR or an employment lawyer where you hire.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/hr-recruiting-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/hr-recruiting-skills --skill role-intake-scorecard
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/hr-recruiting-skills
/plugin install hr-recruiting-skills@hr-recruiting-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 16 skills

| Skill | What it does |
| --- | --- |
| [candidate-rejection-messages](skills/candidate-rejection-messages/SKILL.md) | Writes respectful, prompt candidate updates and rejection messages for each stage of hiring, from application to final interview, plus how to give useful feedback safely, handle a candidate who asks why, and close out a role so nobody is left waiting. |
| [candidate-sourcing-outreach](skills/candidate-sourcing-outreach/SKILL.md) | Plans where to find candidates for a role, builds search strings for professional networks and job sites, and writes short, personal outreach messages and one polite follow-up that respect consent, privacy law and platform rules. |
| [fair-hiring-audit](skills/fair-hiring-audit/SKILL.md) | Audits a whole hiring process stage by stage for fairness and consistency, covering the ad, application form, screening, assessments, interviews, decisions, offers, accommodations, candidate data and automated tools, and produces a ranked list of fixes with owners. |
| [hiring-funnel-metrics](skills/hiring-funnel-metrics/SKILL.md) | Measures a hiring process with clear definitions for time to hire, time to fill, stage pass-through rates, offer acceptance, source of hire, candidate experience and early quality of hire, and checks stage outcomes across groups for adverse impact with small-sample caution. |
| [interview-debrief-decision](skills/interview-debrief-decision/SKILL.md) | Runs the hiring debrief so the decision rests on written evidence against the scorecard, with ratings submitted before discussion, a set speaking order, a check for bias and missing evidence, and a recorded hire or no-hire decision with reasons. |
| [job-ad-bias-review](skills/job-ad-bias-review/SKILL.md) | Reviews a job ad or application form line by line for wording and requirements that shut out qualified people, such as inflated requirements, age or gender coded words, needless physical or language demands, salary history questions and inaccessible application steps, and suggests fixes. |
| [job-description-writer](skills/job-description-writer/SKILL.md) | Writes a clear, honest job description and job ad from a role scorecard, with the work described in plain verbs, a short list of real requirements, pay and location stated where possible, and a fair account of the hard parts. |
| [offer-letter-drafter](skills/offer-letter-drafter/SKILL.md) | Prepares a job offer from the hiring decision, covering the approval check, a verbal offer call plan, and a written offer letter with pay, start date, conditions, deadline and what is or is not part of the contract, flagged for legal review where needed. |
| [onboarding-plan-builder](skills/onboarding-plan-builder/SKILL.md) | Builds a new hire onboarding plan from offer acceptance through the first 90 days, with the pre-start checklist, a first-day schedule, a first-week plan, 30, 60 and 90 day goals tied to the role scorecard, a buddy, check-ins and an end of probation review. |
| [phone-screen-script](skills/phone-screen-script/SKILL.md) | Prepares a 20 to 30 minute recruiter phone or video screen with a fixed set of questions, the logistics to confirm, a pay expectations check that avoids salary history, notes in a set format, and a clear pass rule. |
| [reference-check-guide](skills/reference-check-guide/SKILL.md) | Plans and runs reference checks with the candidate's consent, using the same job-related questions for every referee, notes in a fixed format, and clear rules for what to do with mixed or negative feedback. |
| [resume-screening-rubric](skills/resume-screening-rubric/SKILL.md) | Builds a short, consistent rubric for screening resumes and applications against the agreed must-haves, then applies it the same way to every applicant, with evidence noted for each score, knockouts limited to real requirements, and a record that can be reviewed later. |
| [role-intake-scorecard](skills/role-intake-scorecard/SKILL.md) | Runs the intake conversation with a hiring manager and turns it into a role scorecard with the outcomes for the first year, the few skills that predict them, must-haves versus nice-to-haves, and the evidence each interview stage will collect. |
| [salary-range-builder](skills/salary-range-builder/SKILL.md) | Sets a pay range for a role from market data and internal pay, with a midpoint, a min and max, a rule for where new hires land, a check against what current staff in similar roles earn, and notes on pay transparency rules that differ by place. |
| [structured-interview-builder](skills/structured-interview-builder/SKILL.md) | Turns a role scorecard into a structured interview kit with behavioural and situational questions for each competency, follow-up probes, a 1 to 4 rating scale with written anchors, a fixed interview order and an interviewer guide. |
| [work-sample-assignment-design](skills/work-sample-assignment-design/SKILL.md) | Designs a fair work sample or take-home assignment that mirrors a real task from the job, with a strict time box, a written brief, a scoring guide set before any submission, rules on payment and ownership of work, and adjustments for candidates who need them. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| We need to hire someone but nobody agrees what the role actually is. | [role-intake-scorecard](skills/role-intake-scorecard/SKILL.md) |
| Write a job description that the right people will actually apply to. | [job-description-writer](skills/job-description-writer/SKILL.md) |
| I have 200 resumes and no fair way to shortlist them. | [resume-screening-rubric](skills/resume-screening-rubric/SKILL.md) |
| Every interviewer asks different questions and we argue in the debrief. | [structured-interview-builder](skills/structured-interview-builder/SKILL.md) |
| How do I tell a candidate no after the final interview without sounding cold? | [candidate-rejection-messages](skills/candidate-rejection-messages/SKILL.md) |
| Our new hire starts Monday and we have no onboarding plan. | [onboarding-plan-builder](skills/onboarding-plan-builder/SKILL.md) |

## Who it is for

For founders, hiring managers, recruiters and small HR teams who hire without a large talent function, and for anyone who wants an agent to help them hire on evidence rather than gut feeling. You get skills that agree what the role needs before the ad goes out, write ads that do not shut people out, screen and interview every candidate against the same written standard, run a debrief that ends in a recorded decision, make a clear offer, and plan the first 90 days. The skills draft and check; the user approves and sends every message, offer and decision.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the role-intake-scorecard skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a structured interview?

A structured interview asks every candidate the same job-related questions in the same order and scores each answer against written anchors for weak and strong answers. Research on hiring methods has found it predicts job performance better than an unstructured conversation, and it is easier to show it was fair.

### What should a job description include?

The title people search for, a short summary of the work, what the person will do, a short list of true requirements, pay, location and working pattern, and how the hiring process works. Leave out any requirement the process will never test.

### What questions are illegal to ask in a job interview?

In many countries you should not ask about age, marriage, pregnancy or children, religion, ethnicity or national origin, health or disability, and in a growing number of places salary history. The protected list and the rules differ by country and region, so check the law where you hire and keep every question tied to the job.

### What is the difference between time to hire and time to fill?

Time to hire counts the days from a candidate's first application or contact to the day they accept the offer. Time to fill usually starts earlier, when the role is approved or posted. Write down which start point your team uses and report the median.

### What is the four-fifths rule in hiring?

It is a rule of thumb in United States federal guidelines: if one group's selection rate at a stage is below 80% of the highest group's rate, that may indicate adverse impact worth reviewing. It is a screening check, small samples make it unreliable, and other countries use different tests.

### How do you write a candidate rejection email?

Say the decision in the first sentence, thank the person for the time they gave, and match the effort to the stage: one line after an application, a personal note after interviews. Give only reasons that are in the written decision record, and never anything about a protected trait.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/hr-recruiting-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
