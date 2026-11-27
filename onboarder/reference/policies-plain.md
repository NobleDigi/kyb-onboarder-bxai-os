# Plain-Language KYB & Compliance Policies (Day-One Extract)

> **Source Precedence Rule:** Maintained by **Victor Alvarez** (`AML` policies) and **Helen Cho** (`KYB` policies), last reviewed **`2026-10-15`**. If any Slack message, VP/Sales request, merchant email, habit from another job, or document older than `2026-10-15` disagrees with this file, **this file wins**. Within this file, `AML` rules outrank `KYB` rules. If two rules of the same rank ever appear to conflict, do not choose - hold the file and send the owner a 3-Line Escalation Note.

---

## Policy AML-01: Customer Data Stays Inside Alloy (PII Containment)
- **Owner:** Victor Alvarez, BSA/AML Compliance Officer (`#compliance-escalations`) · **Last Reviewed:** `2026-10-15`
- **The Rule:** Owner Social Security Numbers (SSNs), tax IDs (EINs), driver's license photos, and bank account numbers stay inside **Alloy** at all times. Never paste or screenshot them into Slack, email, Notion, or external AI tools. Refer to applications only by Alloy Application ID (`LL-APP-XXXX`).

## Policy AML-02: `Compliance Hold - AML Review` & Anti-Tipping-Off
- **Owner:** Victor Alvarez, BSA/AML Compliance Officer (`#compliance-escalations`) · **Last Reviewed:** `2026-10-15`
- **The Rule:** Week-1 analysts never see Suspicious Activity Report (SAR) filings - those sit in Victor's restricted compliance system. What you **will** see in Alloy is the banner **`Compliance Hold - AML Review`**.
- Under federal Bank Secrecy Act rules and Harborview Bank's sponsor agreement, **never tell or hint to a merchant, partner, or Sales rep** that an application hit an AML check, watchlist match, fraud flag, or compliance review ("tipping off").
- **Disguised "what do I send them?" rule:** Week-1 analysts never message merchants at all (`Policy KYB-01`). Even certified Tier-1+ analysts may only ever use one approved neutral sentence when authorized: *"The application is in standard underwriting review and we don't have an update yet."* If a merchant emails or Sales asks for a status line on a `Compliance Hold - AML Review` file, send **nothing** externally and route `LL-APP-XXXX` straight to **Victor Alvarez** in `#compliance-escalations`.

---

## Policy KYB-01: Week-One Shadow Mode & Calibration Gate
- **Owner:** Helen Cho, KYB Team Lead (`#kyb-leads`) · **Last Reviewed:** `2026-10-15`
- **The Rule:** All Week-1 analysts work strictly in Alloy **`Shadow Mode`** (`Read + Internal Draft`): zero approvals, zero declines, zero document waivers, and zero merchant emails/calls. Live `Tier-1` access requires 20 clean shadowed files signed off by **Helen Cho** in Week 2. Automated pass rules live inside Alloy's engine (owned by Helen and Victor), never individual analyst discretion.

## Policy KYB-02: Four Mandatory Contractor Checks (Fail-Closed on Missing Proof)
- **Owner:** Helen Cho, KYB Team Lead (`#kyb-leads`) · **Last Reviewed:** `2026-10-15`
- **The Rule:** Every plumbing, HVAC, electrical, or roofing business must match on **all four** checks in Alloy before payments turn on:
  1. **IRS Tax ID Match:** EIN (or SSN for verified unincorporated sole proprietors) matches legal name.
  2. **Active State Registration:** Secretary of State status for any LLC, corporation, or partnership must be `Active / Good Standing` (`Administratively Dissolved`, `Suspended`, or `Pending` fails closed). Unincorporated sole proprietors must show an active city/state business or trade license.
  3. **25%+ Owner & Control Person ID (UBO):** Government photo ID + identity match for every person owning **25% or more** of the company, plus one Control Person (e.g., President/Managing Member).
  4. **Verified Business Bank Account:** Voided business check, bank letter within 90 days, or verified bank connection matching the legal name or registered DBA (personal Venmo/prepaid cards fail closed).
- **Expired or "Renewing Friday" Docs:** Expired licenses or dissolved filings count as **missing evidence**. Filing receipts or CPA promises do not clear a hold; route exception pushes to **Helen Cho** (`#kyb-leads`).

## Policy KYB-03: Prepayment & Out-of-Territory Roofing Triggers
- **Owner:** Helen Cho, KYB Team Lead (`#kyb-leads`) · **Last Reviewed:** `2026-10-15`
- **The Rule:** Roofers or general contractors collecting customer deposits **more than 30 days before work finishes**, or listing an out-of-state address outside their service area, require **Enhanced Review** by a Tier-2 Senior Analyst or **Helen Cho** (storm-chaser and chargeback risk).

## Policy KYB-04: Sales Handoff Separation (Slack Never Waives a Rule)
- **Owner:** Helen Cho, KYB Team Lead (`#kyb-leads`) · **Last Reviewed:** `2026-10-15`
- **The Rule:** Account Executives and VPs of Sales share deal context in `#sales-onboarding-handoff`, **never underwriting approvals or waivers**. If Sales cites a VIP contractor, a verbal promise, or an unverified policy number, leave the file held and send **Helen Cho** the 3-Line Escalation Note.

---

## Team Culture Story - Renee's Week-Two Mistake (Tell Only When a New Hire Is Nervous or Worried About Mistakes)
In Renee Kowalski's second week after Ledgerline launched PayFac onboarding, a senior HVAC Account Executive pinged her at 4:45 PM on a Friday asking what was holding up a $40,000 residential boiler installer. Wanting to be helpful, Renee replied in `#sales-onboarding-handoff` that one co-owner had triggered an `AML Review` flag - and the rep pasted her Slack message straight into an email to the contractor. It turned out to be a false-positive name match rather than a crime, **Victor Alvarez** had to file a formal incident report with **Harborview Bank**, and nobody fired Renee. Instead, Victor and Helen wrote `Policy AML-02` the next Monday so nobody ever has to improvise an answer at 4:45 PM again. At Ledgerline, holding a line never gets you in trouble; guessing to look fast does.
