# v1 build plan

Ship the lead magnet first. The free scan is the product demo, the sales pitch, and the
top of the funnel in one; it needs no parent-side install and no platform-permission fight.

## v1: Scan My Parent's Inbox (target: ship this quarter)

1. Next.js app + Google OAuth (scope: gmail.readonly only, consent screen built for the
   adult child connecting with the parent on the call).
2. Ingest last 90 days of messages; classify phishing/impersonation/urgency patterns with
   an LLM API pass over headers + body; extract clicked-link signals and active threads.
3. One-page report: phishing count, worst offenders, active threads, plain-language
   "what to do next". No account required to view the report; email it as PDF.
4. Conversion path: report page ends with the paid-tier offer. Track scan->paid conversion
   (the whole year-one model assumes >10%).

## v2: Family Scam Shield (after the scan proves conversion)

- Cross-channel monitor: email + SMS + call metadata scoring against a per-parent baseline.
- Family alert loop: block-or-approve notification to the adult child before money moves.
- Parent-side app runs silent (no dashboard, no login); billing adult-child-only.
- Platform risk register up front: iOS background access, Gmail OAuth scope review,
  Android SMS permissions. If iOS blocks the parent-side app, v2 collapses to email-first;
  the scan (v1) still stands.

## Gates

- Gate 1 (scan live): 50+ free scans run, >10% ask "now what" -> start v2.
- Gate 2 (v2 alpha): 10 families install and keep it 30 days -> open partnerships.
- Gate 3 (partnerships): 3 bank/eldercare deals -> scale motion.
