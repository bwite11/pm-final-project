# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** Field delivery driver using the RouteLogic mobile app to start routes, log deliveries, and report failed drops on active shifts.
- **Primary success metric (M3), your leading indicator:** Increase in-app stop-completion/delivery-logging rate (targeting +25% in-app stop completions and -40% SMS/manual stop workarounds).
- **Moment of misery (M2), the specific friction blocking the goal:** Marking a stop delivered takes 3 taps across 3 screens and core daily actions sit 2–3 menus deep without a streamlined home screen—pushing drivers (often in bad weather or with hands full) to text dispatch instead.
- **Guardrail metric (M3), what must not drop or break:** Core Dispatch CSAT (staying at/above 4.3 baseline) and live-board/app stability so faster driver actions never break downstream visibility.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B1 (One-Click Compliance Checklist), B5 (Step Progress Indicator), and B6 (Driver Alert Notifications) — B1 directly collapses the high-friction compliance bottleneck (64% daily driver usage, 2.8 CSAT), B6 gives drivers immediate push alerts on route/compliance updates instead of relying on off-platform texts, and B5 removes navigation confusion with lightweight UI clarity.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I overrode B6 (Driver Alert Notifications) up from Value 4 to 5 (Effort 2) because M2 interviews showed drivers and dispatchers falling back to texts/WhatsApp when updates don't push in real time; I also overrode B8 (Fleet Analytics Manager View) down from Value 3 to 1 and B7 (Contextual AI ETA Display) down from Value 3 to 1 because neither moves in-app stop completion during our 4-week pilot.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes—the baseline prompt initially gave mid-range value (3/5) to B8 (Fleet Analytics Manager View, Sales) and B7 (Contextual AI ETA Display, M3 Adoption). M2 interviews showed all seven drivers prioritized speed on core daily actions over new features, while Managers already score Reporting at 4.5 CSAT and AI ETAs sit at only 11% driver adoption.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes—it initially underweighted B5 (Step Progress Indicator, M3 Funnel) and B6 (Driver Alert Notifications) compared to flashier AI/reporting items, even though M3 funnel and CSAT data show heavy workflow drop-off and frontline friction (2.8 Driver Compliance CSAT and 31 minutes lost daily to manual workarounds) that lightweight step visibility and real-time push alerts directly relieve.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** B1 (One-Click Compliance Checklist), B6 (Driver Alert Notifications), and B5 (Step Progress Indicator) — together they cut daily compliance friction, replace off-platform SMS check-ins with real-time alerts, and clarify multi-step navigation within our 4-week pilot capacity.
- **What I cut, and the “no” I’m protecting the scope from:** I cut B7 (Contextual AI ETA Display) and B8 (Fleet Analytics Manager View) to protect our 2-engineer, 4-week pilot from Sales-driven executive reporting and low-adoption AI clutter (11% driver usage) that won't reduce frontline taps or SMS workarounds.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/bwite11/pm-final-project/blob/main/04-roadmap/velocity-roadmap.png
- https://github.com/bwite11/pm-final-project/blob/main/04-roadmap/velocity-roadmap%202.png
