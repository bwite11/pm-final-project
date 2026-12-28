# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** One-Click Compliance Checklist (B1) — Collapses compliance verification into a smart, pre-filled coordinator workflow to cut the 11.6-minute compliance gap (2.2 CSAT) and reduce post-assignment abandonment during the 4-week pilot.
- **My finalized Must-Haves (after overriding the AI):** Pre-filled compliance checklist drawer/modal (auto-populating route, vehicle, and assignment fields), single-click sign-off & confirmation to cut the 11.6-minute compliance gap, and inline missing-field highlights so coordinators don't re-enter static data.
- **What I demoted from Must → Should/Won’t, and why:** Demoted separate live-board writeback polish and secondary reporting/export items to Should Have or Won't Have (Now)—keeping the 4-week pilot strictly focused on the core pre-fill + one-click sign-off loop so 2 engineers and 1 designer don't over-engineer schema/sync changes before validating workflow speed.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** Explicit non-negotiables and safety/scope boundaries tied to real numbers: it locks down exact acceptance criteria, measurable eval targets (+25–35% workflow completion, reducing the 11.6-minute compliance gap to < 60s in prototype runs, and 0% accidental sign-offs on missing/conflicting compliance flags), hard useState/no-API prototype constraints, and explicit exclusions (like B2 auto-fill and B9 PDF export) so engineers and designers can't drift into scope creep or fabricate "verified" compliance states.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** Testing the Lovable prototype caught a race condition in my PRD flow: a rapid double-click could skip the confirmation receipt, so I had to tighten the sign-off/receipt guard and make sure the shift-handoff transition and local fixture reset behavior were explicitly wired in the PRD (rather than assuming a single click always lands cleanly on the receipt screen).
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** https://lovable.dev/preview/uIIfJPFWg5aHMMoZsSLN0iqSIBD2XS3A
