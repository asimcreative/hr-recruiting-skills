---
name: salary-range-builder
description: Sets a pay range for a role from market data and internal pay, with a midpoint, a min and max, a rule for where new hires land, a check against what current staff in similar roles earn, and notes on pay transparency rules that differ by place. Use when someone asks "what should we pay for this role", "set a salary band", "build a pay range", "is this offer fair compared to the team", "we need a range for the job post", "compa-ratio" or "pay transparency law".
license: MIT
---

# Salary Range and Pay Band Builder

A pay range answers two questions: what the market pays for this work, and what this company can and will pay. Guessing either causes trouble. Too low and good candidates walk away late in the process. Too high, or set case by case, and new hires out-earn experienced staff in the same job, which people find out about. This skill builds a range from data, ties it to a rule, and checks it against current pay before anyone posts it.

## What to collect

- The role scorecard and level. Pay follows the job and level, not the person.
- The location or locations the person may work from, and whether the company pays the same everywhere or by location.
- Market data. Ask the user what they have: a paid salary survey, a compensation data tool, government wage statistics, or public pay ranges in comparable job ads. Note the source, date, sample size where shown, and what it measures (base only, or base plus bonus).
- Current pay of staff in the same or similar roles and levels, if the user can share it. Treat it as confidential: use it for this calculation only.
- The approved budget and the company's pay philosophy (for example, paying at the market middle, or above it for hard-to-hire roles).

Do not invent market numbers. If the user has no data, help them find a reliable source and say the range is provisional until they do.

## Clean the market data

- Match on the job content and level, not only the title. A "manager" at a small company may match a "senior specialist" elsewhere.
- Match the location and the pay element. Compare base salary with base salary.
- Age the data. If a survey is a year old, ask the user what adjustment, if any, they want to apply, and record it.
- Look at more than one source where you can. If sources disagree widely, report the spread instead of averaging it away.

## Build the range

A common structure sets a midpoint from the market point the company targets, then a spread around it. The spread width is a company choice; wider ranges are typical for senior roles where skill varies more.

```text
market_point   = market value at the chosen target (e.g. the median)
midpoint       = market_point adjusted by the pay philosophy
minimum        = midpoint x (1 - half_spread)
maximum        = midpoint x (1 + half_spread)
```

Hypothetical example: say cleaned data puts the market median for the role at 60,000, the company targets the median, and it uses a total spread of 40% of the midpoint (20% each side).

```text
midpoint = 60,000
minimum  = 60,000 x 0.80 = 48,000
maximum  = 60,000 x 1.20 = 72,000
```

Pay teams often quote range spread as (max - min) / min instead. For this range that is 24,000 / 48,000 = 50%. Say which definition you use, so a "40% range" means the same thing to everyone.

Then set a rule for new hires, such as: a hire who meets the must-haves starts in the lower half; one who exceeds them can start near the midpoint; the top of the range is kept for growth in the role. Write the rule down so offers do not drift case by case.

## Check against current staff

1. List current staff in the same job and level with their pay and time in the role.
2. Mark anyone below the new minimum. They are a pay equity issue to raise with the user now, not after the new hire starts.
3. Check the planned offer zone. If a new hire would earn more than a peer doing the same work at the same level and performance, the user needs to decide what to do about the peer.
4. Use compa-ratio to compare people on one scale: compa-ratio = pay / range midpoint. In the hypothetical range above, a peer paid 51,000 has a compa-ratio of 51,000 / 60,000 = 0.85, and a new hire offered 57,000 would sit at 0.95. If the newcomer has less experience in the role than the peer, that gap needs a reason the user can explain.
5. If the user has lawful access to demographic data, check for pay gaps by gender or other groups within the same job and level. Unexplained gaps are a legal and trust risk in many places. Recommend a proper pay equity review with HR or counsel if gaps appear.

## Pay transparency and other rules

- Some places require pay ranges in job ads, require employers to give a range on request, or ban asking candidates about past pay. The European Union adopted a pay transparency directive that member states are putting into national law, and several US states and cities have their own rules. Details and dates differ and change; ask the user where they hire and tell them to check the current official rules.
- Minimum wage, overtime eligibility and similar thresholds differ by country and region. Check them for every location.
- Do not quote legal limits or required ranges from memory.

## Output

```text
ROLE / LEVEL: [..]             LOCATION BASIS: [..]
SOURCES: [name, date, what it measures, sample]
MARKET POINT: [..]   PHILOSOPHY: [..]
RANGE: min [..]  mid [..]  max [..]   CURRENCY: [..]
NEW HIRE RULE: [..]
INTERNAL CHECK: [n] staff in role; [n] below min; offer zone vs peers [..]
FLAGS: [pay equity, transparency rules to confirm, data gaps]
```

Give this to the user as a recommendation. They and whoever owns pay approve the final range. Do not publish it or share staff pay with anyone.
