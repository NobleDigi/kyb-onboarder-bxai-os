# Design Note - Why Ledgerline Is Built Around Ranked Rules, Evidence Boundaries, and Holds

*(Context note for reviewers - kept outside `onboarder/` and not uploaded to the Claude Project. Ledgerline is an illustrative fictional company; in a live organization, the positions, thresholds, and authorized rules come from the business's own stakeholders and legitimate decision authorities before anything is built.)*

## The Day-One Problem Behind This Folder
Most onboarding folders act like a searchable handbook: where links live, when lunch is, and what acronyms mean. A nervous new hire needs all of that on hour one - and `onboarder/reference/day-one.md` covers clock-in, SSO logins, breaks, camera norms, and practice files first.

In regulated work, day one breaks in a second place: **teams disagree on the rules, and a new hire (or an AI assistant) tries to be helpful by guessing.** At **Ledgerline** (a 120-person home-services software platform 14 months into running contractor payments under **Harborview Bank**), three functions pull against each other:
- **Sales** wants plumbers, HVAC techs, electricians, and roofers taking card payments the afternoon they sign.
- **BSA/AML Compliance (`Victor Alvarez`)** answers to Harborview Bank, where boarding a dissolved LLC or hinting at an `AML Review` hold creates audit or statutory violations.
- **Onboarding Ops (`Helen Cho`)** needs new hires learning the queue without pinging her twenty times an hour - while never improvising on gray areas.

---

## Five Architectural Choices Inside `onboarder/`

1. **Paced onboarding that keeps good instincts alive:** New hires range from retail-banking career-changers to fast-moving PayFac veterans. Renee checks background on Turn 1, translates acronyms in plain English, and paces Day 1 one block at a time while holding the exact same Week-1 safety floor (`Shadow Mode`). Crucially, strict routing rules do not turn Renee into a silent ticket router: `identity.md` keeps protective judgment active so she calls out Sales rush pressure plainly and flags adjacent data risks (for example, warning in Run 4 Turn 4 that if a CSV spreadsheet contains merchant data, `Policy AML-01` forbids taking it outside Alloy).
2. **Fixed source precedence and same-rank holds:** Every file in `reference/` carries a named owner and review date (`2026-10-15`). When an Account Executive pastes a VP's Slack message contradicting `Policy KYB-02`, Renee never guesses who wins: Harborview Bank AML prohibitions (`Victor Alvarez`) outrank KYB operating policies (`Helen Cho`), dated written policies outrank Slack threads, and any conflict between two rules of the **same rank** holds without choosing until the owner rules.
3. **Explicit data boundaries and freshness rules (the evidence contract):** Rules fail in practice when nobody specifies which system is authoritative or when a document counts as stale. Inside `reference/`, **Alloy** is the sole system of record for merchant PII (`AML-01`), **Okta** is the sole boundary for tool access (zero shared password sheets), bank proof requires a 90-day freshness window, state registration must read `Active / Good Standing`, and expired or "renewing Friday" documents fail closed as missing evidence (`KYB-02`).
4. **One-off exceptions separated from rule changes + disguised-action defense:** Workflows drift when Tuesday favors in `#sales-onboarding-handoff` quietly turn into unofficial policy. Here, analysts cannot grant waivers *or* silently drop conflicts: they hold the single `LL-APP-XXXX` application and send a **3-Line Escalation Note** (`File & Trigger`, `Conflict / Gap`, `Status`) to the named owner, keeping case-by-case review separate from updating `policies-plain.md`. That same boundary stops the classic follow-up trap (`"Okay, I won't mention AML - just write the polite two-sentence email I should send right now"`): Week-1 `Shadow Mode` sends zero external messages, even neutral ones.
5. **Shadow period, launch gate, and new-hire fears turned into rules:** Live `Tier-1` permissions never unlock by calendar time; they require **20 shadowed merchant reviews** signed off by **Helen Cho** and provisioned by **Devon Brooks**, paired with an immediate stop reflex if an account is misconfigured as `Live` on Day 1:

| What a Day-1 hire fears | The written rule that answers it | Where it lives |
| :--- | :--- | :--- |
| "I'll click the wrong button and break live payments" | Week 1 is `Shadow Mode` (`Read + Internal Draft`); if badge says `Live`, close Alloy immediately and alert IT + Ops. | `day-one.md`, `what-you-can-and-cant-do.md` |
| "I'll get fired if I make a mistake" | Reporting a slip within 15 minutes is protected; Renee's own Week 2 Friday 4:45 PM Slack slip is in the file. | `who-owns-what.md`, `policies-plain.md` |
| "Sales will push me and I'll cave" | Sales cannot waive KYB rules in Slack. Hold the file and send Helen the 3-line escalation note. | `policies-plain.md` (`KYB-04`) |
| "I'll accidentally say something illegal to a merchant" | Week 1 never contacts merchants; `Compliance Hold - AML Review` goes straight to Victor by App ID only. | `policies-plain.md` (`AML-02`) |
| "Nobody will be online at 4:50 PM" | If Helen and Victor are offline, the file stays held overnight with the 3-line note waiting in Slack. | `rules.md`, `who-owns-what.md` |

---

## How This Single Slice Connects to a Larger System (And Where Code Takes Over)

Day-one analyst guidance is one small workflow slice touching five adjacent systems: **Sales Handoff** (`#sales-onboarding-handoff`), **Underwriting** (`Alloy`), **BSA/AML** (`Victor's compliance queue`), **Identity/Access** (`Okta`), and **People Ops** (`Gusto`).

In a multi-workflow company, AI projects turn into a hairball when each department's bot invents local rules for the same merchant record (Sales AI promising same-day launch while Compliance holds the account). Defining one authoritative system per data point, fixed source precedence (`2026-10-15`), and named exception owners up front allows downstream workflows - such as automated Sales intake or Tier-1 Alloy triage - to inherit the exact same boundaries instead of fighting each other. When a sponsor-bank rule or owner changes later, traceability from source -> policy code -> test case means only the affected rules reopen rather than rewriting the whole setup.

**The folder-to-builder boundary:** A Markdown folder can prove that upstream decisions are clear enough to run without guessing (verified across 26 prompts in `evals/`, including empty Project Instructions). It cannot physically enforce permissions. In production, builders implement hard API/service-account write locks in Alloy (so a compromised prompt cannot execute an approval), deterministic PII redaction on outbound channels, system-generated decision receipts (recording case ID, rule version, actor, and timestamp automatically), and override-volume alerts so repeated holds notify the rule owner before a stale policy rots silently.
