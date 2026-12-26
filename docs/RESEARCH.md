# Verified research: Don't Click That (scam bodyguard for your parents)

Source: Ideabrowser idea #4824 "Fraud blocker for the inbox, the texts, & the phone"
(https://www.ideabrowser.com/hub/ideas/scam-protection-app-that-monitors-aging-parents-inboxes),
verified research run 2026-12-24 (agent-researched, human-approved, 7 load-bearing claims
confirmed against source). Full receipts live in the linked report; named sources below.

## Verdict

**GO, medium confidence.** Scores: pain 9, timing 7, feasibility 5, opportunity 6.

The pain is loud and the losses are catastrophic, but nobody searches for the family-wide
product yet and Aura Family already sits in the lane. Lead with the free "Scan My Parent's
Inbox" magnet and win the first 500 customers one at a time in r/AgingParents and through
bank/eldercare partnerships. The clock: 12-24 months before Apple and Google ship a
family-alert hook on their free on-device detection.

## Where the research moved from the original brief (drift notes)

1. **Demand**: zero US search volume on every family framing ("scam protection for elderly
   parents", "family scam alert app", etc.). Real volume sits on single-channel generic terms
   (robocall blocker 2,400/mo) and carrier brands (t-mobile scam shield 9,900/mo). Demand is
   real on Reddit (r/AgingParents, r/eldercare) but never surfaces as search intent.
2. **Market**: the wedge is narrower than the brief implies. Aura Family ($29-32/mo, 5 adults)
   already markets elder scam-call protection with family alerts; EverSafe has a Trusted
   Advocate + email-scam add-on ($5.99/mo/inbox); Nomorobo Family covers calls + spam texts
   ($79.99/yr); Apple iOS 27 and Google ship free cross-channel on-device detection. A new
   entrant must beat Aura on family UX and beat the free OS layer on judgment quality.

## Why now

- FTC: 250,000 AI voice-clone complaints in Q1 2026 alone (more than all of 2024); success
  rate 12% (2024) to 34% (2026); ~30 seconds of social-media audio clones a voice; average
  loss $12,500, some cases exceed $100K. FTC consumer alert on the "Grandpa, I'm in trouble"
  call issued Nov 18, 2026.
- Adults 60+ lost $3.0B in 2025 (up 5x since 2020); 6,769 six-figure loss reports = 70% of dollars.
- The defense also got cheap: Google Scam Detection (Oct 2026, on-device Gemini Nano, expanded
  beyond Pixel; 5M+ scam calls/texts flagged per month), iOS 26 spam-text detection, iOS 27
  Impersonation Risk Detection (Sept 2026). The judgment call is now commodity compute.
- Buyer primed: AARP January 2026 survey — average fraud worry 7.1/10, 159M US adults worried,
  84% hit by at least one scam in the past year.

## Customer pain (the paying user is the adult child)

40-60 year old adult child, parent 70+, different city, already plays tech support, has had
at least one close call or confirmed loss. The current fix is a kludge (child accounts, bank
alerts, still missing things) and single-channel tools address the senior, not the family.
When a scam lands, the cleanup lands on the kid. Reddit threads: "my dad fell for four scams
in three weeks", "Exhausted trying to tech-proof my elderly dad against these scams".

## Competition

| Player | Price | Covers | Gap |
| --- | --- | --- | --- |
| T-Mobile Scam Shield / AT&T ActiveArmor / Verizon Call Filter | free-$7/mo | calls, spam texts | per-line, no family view |
| Nomorobo | $2.99/mo, Family $79.99/yr | calls + spam texts, AARP partner | no email, no family loop |
| RoboKiller | $10-13/mo, 10M+ downloads | calls + texts + answer bots | single user |
| Norton Genie / Bitdefender Scamio | free | on-demand paste-a-message verdict | not always-on |
| Carefull | $29.99/mo (free via bank partners) | bank accounts, 30+ red flags | finance only |
| EverSafe | $7.49-26.99/mo (+$5.99/mo email add-on) | elder financial abuse, Trusted Advocate | finance-first, email bolted on |
| Aura Family | $29-32/mo, 5 adults | identity + calls + texts + $1M insurance | bundle; alert is a notification, not a decision loop |
| Apple / Google | free, on-device | texts, calls, voicemail | addresses the user, no family cross-account view |

**The gap nobody owns:** an always-on family dashboard reading email, texts, and calls
together, scoring each event against a parent-specific baseline, and routing the decision to
the adult child *before* money moves. Aura could close it in a quarter; so could Google with a
family-link dashboard. Build the family UX first; the AI judgment is commodity.

## Offer and pricing

| Tier | Price | What it is |
| --- | --- | --- |
| Scan My Parent's Inbox | free | OAuth-connect a parent's Gmail once; one-page report: phishing hits, clicked links, active scam threads, last 90 days |
| Family Scam Shield | $19/mo or $179/yr | one parent across call + text + email, alerts to the adult child |
| Family Plus | $34/mo or $299/yr | two parents + read-only bank monitoring (Plaid), wire/transfer flags |
| Concierge Response | $99/incident | a human on the line during a live voice-clone or urgent-wire attack |

Billing stays with the adult child; the parent never sees a charge or a dashboard.

## Distribution (nobody searches for this)

- First 100 customers one at a time from six subreddits (r/AgingParents 90.6K, r/eldercare,
  r/Scams, r/personalfinance, r/UKPersonalFinance, r/techforlife). r/AgingParents bans product
  posts: comment with real help for four weeks, drop the free scan link only when asked.
  Expect 2-5 signups per useful thread.
- $500 paid test on carrier-brand searches (T-Mobile Scam Shield, RoboKiller as negative-keyword
  intercepts, $3-5 CPC).
- Partnerships ship in batches: bank fraud teams (white-label $4-6/account/mo, wire>$5K
  triggers a scam-check offer), eldercare agencies ($30 referral per activated family),
  estate attorneys. Each closed partner is worth 50-500 customers; 6-12 month sales cycles.
- Content engine: one weekly scam explainer (voice-clone calls, fake IRS texts, Medicare
  phishing), cross-posted, ending with the free scan.

## Napkin math

Year one: ~120 useful Reddit comments in 90 days -> 360 free scans -> 15% to paid -> 54
families -> scale to ~500 paying at ~$17 blended ARPU -> $90K-$130K ARR including concierge.
Honest ceiling: ~800K addressable families (2M US adults 60+ hit by fraud, 40% with a
concerned adult child), 2% five-year penetration, $8M-$15M ARR — a strong cash business,
not a unicorn.

## Founder fit and kill risks

Who wins: someone handling tech for a 70+ parent, shipping consumer software, patient with an
18-month one-at-a-time grind. The founder's own parent is user zero.

Kill risks: (1) Apple/Google platform rules on background Messages/call access and Gmail OAuth
scopes; (2) the free OS layer adding a family hook in iOS 28 / Android 17 — 12-24 month window;
(3) Aura sharpening its elder-family messaging; (4) the parent refusing or uninstalling the
app — install friction is the biggest churn driver.

Skill bars: distribution 9/10 (hardest), trust/privacy 9/10, partnership sales 8/10,
product taste 6/10, technical 4/10 (the judgment layer is an LLM API call; the moat is the
family loop, not code). Capital $15K-$40K. Time to revenue 60-90 days.
