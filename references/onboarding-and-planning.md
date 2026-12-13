# First-use onboarding and planning

## Progressive first-use questions

Before asking, inspect the conversation and available calendar-discovery tools. If a scheduling date range is already provided, do not ask for it again. Discover accessible calendar *names and write capability*, without displaying event contents unless the user authorized reads.

1. For a new **planning** request: “Which week should we plan, and what childcare coverage do you need each day?” If dates/timezone are known, ask only for missing coverage windows.
2. For a new **import** request: inspect the supplied schedule before asking anything. Ask about unreadable dates or times only when essential; no coverage survey is required.
3. Before **calendar publishing**: “I can access [calendar names]. Which writable calendar should receive au pair shifts?” Ask only if a target is missing or ambiguous. If one target was expressly selected earlier, reuse it after validating current permissions.
4. Ask which **jurisdiction/program** applies (U.S. standard au pair, U.S. EduCare, other au pair scheme, nanny/other caregiver) and whether the sponsor/contract has tighter restrictions. For importing historical times, do not block parsing on a missing jurisdiction, but avoid compliance conclusions.
5. Ask for relevant **fixed constraints** (au pair class/study, unavailable days, parental commitments, daycare/school hours, pickups requiring travel buffers, alternate care). Ask for **soft preferences** (avoid split shifts, start time preference, preferred day off) only when a planning choice depends on them.
6. Offer configurable event title and reminders after a usable schedule exists, rather than upfront if the user only asked for a draft.

Do not collect child birth dates, contact details, school names, addresses, medical information, or immigration identifiers unless the actual user task requires them. Use generalized labels such as “school pickup” for calendar notes by default. Don't assert consent from anyone whose schedule is being drafted.

## Calendar availability and conflicts

- Categorize discovered calendars: writable destination, permitted read-only context, inaccessible, missing connector.
- Seek permission to examine events on other adult calendars rather than reading every accessible calendar by default.
- Busy blocks from a calendar are **constraints to discuss**, not automatically caregiver unavailability. Parent meetings may increase demand for childcare; au pair classes may prohibit a shift; these are different semantics.
- The family can plan offline, and the skill may provide `.ics` export if supported, even when calendar access is unavailable.

## Scheduling procedure

1. Build a table of required childcare windows each day; exclude coverage already provided by school/daycare and other confirmed providers. Account for handoff and transit buffers explicitly where the user specified them.
2. Place the caregiver's **unavailable** windows, rest days, existing shifts, and maximum allowable time as hard constraints.
3. Place high-priority coverage segments into valid work intervals. Avoid implied unbroken paid coverage during a break. Split shifts count as separate intervals and their break is excluded from worked hours.
4. Optimize soft preferences only after safety and coverage constraints: fewer split shifts, consistent hours, preferred start/end, fewer last-minute changes, equitable weekend distribution if requested.
5. Calculate day/week hours and rest windows. If essential coverage exceeds available hours, surface the uncovered times and propose alternative childcare or parent coverage. Do not invent an infeasible schedule.
6. For competing options, explain their trade-offs in plain language (e.g., “A covers all morning school runs but uses a split shift Thursday; B avoids split shifts but leaves 45 minutes Friday uncovered”).

## Learn from an approved week without overfitting

Treat prior approved and actual schedules as separate evidence: the plan shows what was agreed, not necessarily hours actually worked. Use recent weeks to identify typical starts, school runs, handoffs, evening coverage, split shifts, weekend work, and time off. A single unusual start, short shift, or Saturday is not a recurring rule. Ask only about material exceptions; distinguish observed patterns, user-confirmed rules, and hypotheses. Never copy a previous week's shifts into a new week without checking dates, demand, and availability.

For the target week, read only authorized calendars. Include adjacent days and enough month context to assess relevant consecutive rest and weekend obligations where available. Calendar events can indicate a need for care, alternate care, or a hard personal commitment; calendar busyness alone does not establish any of these. A parent's day off is not automatic childcare coverage, and school attendance must be confirmed for holidays or closures. Treat existing approved caregiver shifts as fixed unless the user asks to revisit them. Do not infer sensitive event details or copy them into a public example.

### Draft options from coverage demand

1. Build a daily coverage ledger: interval, priority (essential/optional), source, confidence (confirmed/inferred/unknown), alternate adult/provider, and whether the caregiver is actually needed. Include commuting and handoff time when applicable. Merge overlapping demand from multiple children/tasks rather than double-counting simultaneous work. Do not subtract school, other adult coverage, or a break unless it genuinely releases the caregiver from duty.
2. Build each option from essential intervals first, with separately confirmed optional coverage; preserve short intervals if genuinely needed. For each gap consider a genuine duty-free split shift, confirmed parent/other-provider coverage, or a continuous shift only if the intervening time is also needed or willingly scheduled and within every limit. Do not assume a short unpaid break permits standby or childcare duty.
3. Generate up to three materially different options when feasible:
   - Coverage-first: cover all confirmed essential demand and identify unresolved intervals.
   - Buffer-first: protect useful daily/weekly flexibility by moving optional care to confirmed alternatives; explicitly identify what is given up.
   - Simplicity/rest-first: reduce split shifts, short call-backs, or weekend work where genuine alternate coverage is available. Do not sacrifice required rest to maximize coverage.
   These are objectives, not mandatory templates. If no real alternative exists, show the best feasible option and decisions needed for additional alternatives.
4. Validate each option independently using an immutable draft manifest. Recompute daily totals from **all** intervals (including short call-backs), weekly totals and remaining daily/weekly minutes. Check for overlaps, unavailable times, rest obligations, workday boundaries, existing shifts and required coverage. If an option fails, label it infeasible, identify the exact reason and suggest changes; do not rank it as a viable option.
5. Compare options on confirmed essential coverage, unresolved gaps, daily/weekly headroom, split-shift burden, weekend/rest status, and which adult/provider must cover each non-au-pair interval. Treat remaining hours as an upper bound on potential changes, not guaranteed availability or a target. Show if any day has zero headroom and flag a week with less than an hour remaining as a planning caution (not an additional program rule). Confirm all assumptions affecting essential care before finalizing.
6. Check rest independently of daily/weekly limits. If the program requires consecutive days off or a full weekend off within a month, examine actual duty-free windows and adjacent approved shifts, not only no-shift date labels. Where relevant, distinguish a full free calendar day from a half day under the sponsor's definition, and show the weekend rotation. If surrounding coverage or sponsor definitions are unknown, mark the check unresolved, not passed. Do not make up a definition of half-day rest.

### Synthetic planning regression

Example: a generic six-day draft contains 44h 45m of work, a day already at 10h, a 45-minute genuinely duty-free gap followed by a 30-minute callback, and Saturday work with Sunday free. In a hypothetical program with 10h/day and 45h/week ceilings:

- Weekly headroom is only 15 minutes, and the capped day has zero headroom. Adding 15 minutes on that day still fails the daily cap.
- Making the gap a continuous work block adds 45 minutes, exceeds the weekly ceiling by 30 minutes, and cannot be recommended without removing or covering another confirmed interval.
- If another adult is confirmed to cover the 30-minute callback, a simpler alternative becomes 44h 15m, with 45 minutes of weekly headroom; show the transferred coverage explicitly. If coverage is only a hypothesis, label the option conditional.
- Sunday off alone does not demonstrate satisfaction of consecutive rest or monthly weekend obligations. Check Saturday's end and the next week's first shift, and the other weekends as necessary under the confirmed program rules.
- Do not schedule additional work just to reach 45h. None of these alternatives is approved merely because it is a plausible draft.

Present all comparisons in one compact table, with each option's daily windows, worked hours, unused minutes, essential coverage gaps, alternate caregiver assignments, and outstanding assumptions/rest checks. Keep the user's private schedule in conversation or their private workspace only.

## Reuse of household preferences

If a host has a persistence feature and the user opts in, a compact profile may contain: timezone, week start, program/jurisdiction, maximum scheduled hours, preferred shift title, default target calendar display name (not an immutable ID), permitted conflict calendars, school-day time windows expressed without school names, unavailable windows, and preferred handoff buffers. Recheck calendar IDs/permissions each session. Never store OAuth tokens, passwords, or direct identifiers in a skill profile.
