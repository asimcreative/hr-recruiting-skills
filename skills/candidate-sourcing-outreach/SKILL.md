---
name: candidate-sourcing-outreach
description: Plans where to find candidates for a role, builds search strings for professional networks and job sites, and writes short, personal outreach messages and one polite follow-up that respect consent, privacy law and platform rules. Use when someone asks "where do I find candidates for this role", "write a boolean search", "draft a recruiter message", "how do I source passive candidates", or "write a message to a candidate".
license: MIT
---

# Candidate Sourcing, Boolean Search and Recruiter Outreach

Posting an ad and waiting brings in the people who are already looking. Sourcing reaches people who are not, and it is easy to do badly: copied messages, wrong names, ten follow-ups and spreadsheets of personal data nobody agreed to share. This skill builds a small, targeted list from the scorecard, writes messages that a busy professional would answer, and keeps the work within consent and data rules.

## Start from the scorecard

Before searching, confirm with the user:

- The must-have skills and the outcomes for the first year.
- The approved pay range and location rules, so you do not contact people the role cannot hire.
- Who the message will come from (recruiter or hiring manager) and whether the company name can be shared.
- How many people the user wants to contact this week. Quality beats volume; a short list read with care converts better than a long list sprayed.

## Where to look

Pick channels that match the role, not the ones that are habit.

- **Referrals from the team.** Ask employees for names and ask them to make the first contact, so the candidate hears from someone they know.
- **Professional networks and job sites.** Search by skills and past work, not only by title.
- **Places where the work is visible.** Code repositories, design portfolios, published articles, conference talk lists, open-source contributors, community forums for the trade.
- **Past candidates.** People who reached a late stage before and agreed to be kept on file.
- **Groups that reach people the team underrepresents.** Professional associations, schools and community job boards. Widening the pool is lawful and useful; selecting by a protected trait at the decision stage is not, in many places.

## Building search strings

Most search tools accept some form of boolean logic. Syntax differs by site, so ask the user which one they use and check its help page.

```text
("customer support" OR "customer service" OR "help desk")
AND (SaaS OR software)
AND (chat OR "live chat" OR ticketing)
NOT (intern OR internship)
```

Tips:

- Put synonyms for the same skill in one OR group.
- Search for evidence of the work ("migrated", "launched", "on-call") as well as titles.
- Avoid search terms that act as filters for protected traits, such as graduation years, names of single-gender schools, or "native".
- Save each string with the date and result count so the user can repeat it.

## Writing the first message

Keep it under about 120 words. A good first message says why this person, what the job is, the pay or level, and one easy next step.

```text
Subject: Support lead role, remote in [region]

Hi [first name],

I read your post on cutting first-reply times in a chat queue. We are
hiring a support lead to build that kind of process for a team of six.

The role is remote within [region], pays [range], and reports to our
head of customer experience.

Would you be open to a 20-minute call next week? If the timing is
wrong, a short "not now" is fine and I will not follow up again.

[name, role, company]
```

Rules:

- The personal line must be true and specific. If you cannot find one, the person may not be a good match.
- State the pay range or level. Pay is the first thing many people look for, and a message without it is easy to ignore or to answer with "what does it pay?", which wastes a round.
- One follow-up after about a week is normal. Stop after that unless they reply.
- Never imply a job offer, invent a referral, or say "I saw your profile" when you used a bought list.

## Consent, privacy and platform rules

- Data protection laws in many places, such as the GDPR in the EU and the UK GDPR, apply to candidate data collected through sourcing, even when the data was public. They usually require a lawful basis, telling the person where you got their data (often in the first message), and deleting it when it is no longer needed. Ask the user where they and the candidates are, which laws apply, and what their company policy says.
- Store only what you need: name, contact route, link to public work, notes on fit. Do not copy whole profiles.
- Respect each platform's terms. Many ban automated scraping and bulk messaging. Do not suggest tools that break them.
- If someone says no or asks to be removed, record it and do not contact them again for this or other roles unless they opt back in.
- Email outreach may fall under anti-spam laws as well as privacy laws. Include who you are and an easy way to say no.

## Output and approval

Give the user: the search strings, a short list of candidates with the specific reason each one fits (from public, work-related information only), and a draft first message and follow-up for each. Do not send any message, connection request or email yourself. The user reviews every message and sends it, or explicitly approves each send.
