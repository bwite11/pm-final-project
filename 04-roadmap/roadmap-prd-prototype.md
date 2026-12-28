# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Dispatch/Ops Coordinator using RouteLogic to assign routes, verify compliance, complete shift handoffs, and keep drivers in sync on active routes.
- **Primary success metric (M3), your leading indicator:** Increase in workflow completion rate (targeting +25%–35%) and matching reduction in the 11.6-minute compliance time gap vs. benchmark across post-assignment steps (Log Compliance Checks, Complete Shift Handoff, and File Daily Report).
- **Moment of misery (M2), the specific friction blocking the goal:** Heavy, slow post-assignment workflows—led by Log Compliance Checks (11.6-min gap, 2.2 CSAT), Shift Handoffs (6.8-min gap), and Daily Reports (6.7-min gap)—drive 69% workflow abandonment after route assignment and push teams onto off-platform workarounds (WhatsApp, texts, and calls).
- **Guardrail metric (M3), what must not drop or break:** Core Dispatch CSAT ≥ 4.0 (4.1 baseline), Live Dispatch Board adoption (91%), and Route Optimizer adoption (85%)—with no spike in sync errors or driver mobile crashes.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B1 (One-Click Compliance Checklist since it is the biggest time gaps of 11.4min), B3 (Shift Handoff Wizard ) since this function is the next biggest time gap that impacts coordinators, and B4 (Mobile-First Coordinator Dashboard) since it incorporates 3 core functions in 2 taps, this will help with saving time as well.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I overrode B6 (Driver Alert Notifications) from Value 3 to Value 4 (keeping Effort at 2, still a Quick Win) because our M2 dispatch/sync evidence shows 8–15 minute route reassignments with no push alerts—and 20–60 minute status lags—push teams onto WhatsApp and texts. I kept B1 (Value 5 / Effort 2) and B3 (Value 4 / Effort 2) as the top workflow fixes, and kept B2 (Smart Daily Report Auto-Fill) in Next (Value 4 / Effort 3) so AI review accuracy doesn't overload a 4-week pilot.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No—the ruthless scoring pass properly pushed B8 (Fleet Analytics Manager View, Sales) and B7 (Contextual AI ETA Display, M3 Adoption 11%) down to Value 1 / Effort 4 (Time Sinker). If I used a generic baseline prompt, it would likely over-value B8 (manager dashboard) and B7 (AI ETA) even though M2/M3 evidence shows managers are already satisfied with reporting (4.5 CSAT) and frontline teams need core workflow speed instead.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes—it initially underweighted B6 (Driver Alert Notifications) with a value of 3 and I decided to bump it to a 4 because:

- If you only look at the Snapshot 2 coordinator workflow (Log Compliance Checks at 11.6 min gap), B6 looks secondary—it doesn't directly auto-fill a compliance form.

- The M2 dispatch/sync notes show that when a coordinator reassigns a route, it takes 8–15 minutes to reach the driver with no push alert (plus 20–60 minute status lags), which forces the whole team onto WhatsApp.

- An AI scoring purely off the Snapshot 2 funnel table can easily underrate B6. Bumping it to Value 4 (Effort 2) reflects that fixing those silent delays directly stops the off-platform WhatsApp/SMS workaround loop for both coordinators and drivers.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** B1 (One-Click Compliance Checklist), B3 (Shift Handoff Wizard), and B6 (Driver Alert Notifications—overridden from Value 3 to 4) to cut the 11.6-minute compliance gap, 6.8-minute handoff gap, and off-platform WhatsApp/SMS sync delays during the 4-week pilot.
- **What I cut, and the “no” I’m protecting the scope from:** I cut B4 (Mobile-First Coordinator Dashboard), B7 (Contextual AI ETA Display), and B8 (Fleet Analytics Manager View)—and deferred B5, B9, and B10 to Later—to protect our 2-engineer, 4-week pilot and Core Dispatch guardrails from mobile rebuild scope creep, low-adoption AI work, and executive reporting requests.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://bwite11.github.io/pm-final-project/04-roadmap/velocity-roadmap.html
