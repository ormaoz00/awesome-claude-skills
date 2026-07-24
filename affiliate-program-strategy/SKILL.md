---
name: affiliate-program-strategy
description: Designs a complete affiliate or referral partner program - commission structure, partner tiers, attribution rules, recruiting plan, and fraud controls - grounded in your actual unit economics so payouts stay profitable. Use when launching, repricing, or fixing an affiliate program.
---

# Affiliate Program Strategy

This skill turns "we should have an affiliate program" into a concrete, launch-ready plan: what you pay, who you recruit, how you track it, and what guardrails keep it from losing money.

Most affiliate programs fail for one of three reasons: the commission was picked by copying a competitor instead of deriving it from margin, attribution rules were never written down so disputes poison partner trust, or the program launched with no recruiting motion and sat empty. This skill works backward from your economics and forward through a launch sequence to avoid all three.

## When to Use This Skill

- Launching a new affiliate, referral, or partner-reseller program from scratch
- Setting or repricing commission rates without eroding contribution margin
- Diagnosing an existing program that has partners but no revenue (or revenue but no profit)
- Deciding between affiliate, referral, and reseller models for a given product
- Writing the program terms, attribution policy, and partner agreement outline
- Building a recruiting target list and outreach sequence for potential partners
- Setting up fraud detection and payout-hold policies before money goes out

## What This Skill Does

1. **Derives a Commission Ceiling**: Calculates the maximum sustainable payout from your gross margin, LTV, payback period, and existing blended CAC - so the rate is a decision, not a guess
2. **Designs the Structure**: Chooses flat vs. percentage, one-time vs. recurring, and tiered vs. single-rate based on your pricing model and retention curve
3. **Defines Attribution Rules**: Specifies cookie window, last-click vs. first-click, self-referral rules, coupon-site policy, and paid-search restrictions in writing
4. **Builds Partner Tiers**: Creates a progression ladder with volume thresholds and escalating benefits to retain top performers
5. **Produces a Recruiting Plan**: Identifies partner archetypes, builds a prioritized target list, and drafts outreach
6. **Sets Fraud Controls**: Defines cookie-stuffing, trademark-bidding, and self-dealing detection plus clawback and hold periods
7. **Specifies Tracking**: Recommends platform and tracking approach for your stack, including refund/chargeback reconciliation
8. **Writes the Launch Sequence**: Sequences a phased rollout with success metrics and decision gates

## How to Use

### Basic Usage

```
Design an affiliate program for my product. It's a $49/month B2B SaaS
with about 85% gross margin and 4% monthly churn.
```

### With Your Codebase or Docs

Run from a directory containing your pricing page, billing code, or metrics exports:

```
Look at the pricing and retention data in this repo and design an
affiliate program with a commission rate I can actually afford.
```

### Advanced Usage

```
Design an affiliate program.

Product: [description]
Pricing: [model and price points]
Gross margin: [%]
Monthly/annual churn: [%]
Current blended CAC: [$]
Target payback period: [months]
Existing channels: [what already works]
Constraints: [budget, legal, geographic, platform]

Include the commission ceiling math, attribution policy, a recruiting
target list, and a 90-day launch plan.
```

### Diagnostic Mode

```
My affiliate program has 200 signed-up partners but only 6 have ever
driven a sale. Diagnose it and tell me what to fix.
```

## Instructions

When a user requests affiliate program work:

### 1. Gather the Economics

Ask for (or infer from available files) the numbers the whole design depends on:

- **Pricing model**: one-time, subscription, usage-based, or hybrid; price points
- **Gross margin %**: revenue minus cost of delivery
- **Churn or retention**: monthly or annual, ideally by cohort
- **Average LTV** and how it was calculated
- **Current blended CAC** and payback period
- **AOV / ACV** and any expansion revenue
- **Refund and chargeback rate**

If the user does not have these, do not stall. Use clearly labeled placeholder assumptions, show the math symbolically, and flag exactly which inputs would change the recommendation most.

### 2. Derive the Commission Ceiling

Never open with a rate. Derive the maximum first, then recommend inside it.

```
LTV                      = (ARPU x gross margin %) / churn rate
Max acquisition spend    = LTV / target LTV:CAC ratio    (3:1 is a common floor)
Commission ceiling       = Max acquisition spend - fulfillment/support cost of a partner-sourced customer
Recommended rate         = 50-70% of ceiling, leaving headroom for tier bumps and bonuses
```

Then sanity-check against three things and report each explicitly:

- **Payback period**: for recurring commissions, when does the customer turn cash-positive net of payouts?
- **Blended CAC**: is the effective partner CAC below or near existing paid channels? If it is far above, the program is a subsidy, not a channel.
- **Cannibalization**: what share of partner-attributed conversions would have converted anyway? Assume a meaningful fraction for coupon and brand-search traffic and discount the rate accordingly.

State the ceiling as a hard number and the recommendation as a range with reasoning.

### 3. Choose the Structure

Match structure to the pricing and retention shape:

| Product shape | Structure that usually fits |
|---|---|
| One-time purchase | Percentage of order value, paid once, after refund window |
| Subscription, strong retention | Recurring % for a capped term (12-24 months) or lifetime for top tiers |
| Subscription, weak retention | Flat bounty per qualified customer, paid after a retention threshold |
| High-ACV / enterprise | Flat referral fee per closed-won deal, tiered by deal size |
| Freemium | Bounty on paid conversion only, never on free signup |
| Usage-based | % of first-year consumed revenue, with a cap |

Also decide and justify:

- **One-time vs. recurring**: recurring aligns partners with retention but compounds liability; always cap the term unless margin is very high
- **Flat vs. percentage**: flat is simpler and protects margin on discounted plans; percentage scales with expansion
- **Qualification event**: what counts as a payable conversion (paid signup, retained 30 days, first invoice paid)
- **Payout timing**: hold period matched to refund window plus a fraud buffer

### 4. Write the Attribution Policy

This is where programs generate disputes. Specify each item in unambiguous language:

- **Cookie window**: length, and what resets it
- **Attribution model**: last-click is standard; state it explicitly
- **Multi-touch conflicts**: who wins when two partners touch one customer
- **Self-referral**: prohibited, and how it is detected
- **Existing customers**: not payable; define "existing"
- **Coupon and deal sites**: allowed, restricted, or excluded, and why
- **Paid search**: whether partners may bid on brand terms or trademarks - default to prohibited
- **Email and paid social**: disclosure requirements and list-source rules
- **Refunds and chargebacks**: clawback mechanics and window
- **Dispute resolution**: how a partner contests a missing conversion, and the SLA

### 5. Build Partner Tiers

Design a ladder with thresholds tied to qualified conversions or referred revenue, not signups:

- **Entry tier**: base rate, self-serve onboarding, standard creative
- **Mid tier**: higher rate, co-marketing, early access, named contact
- **Top tier**: highest rate or custom terms, revenue-share extensions, joint content, roadmap input

Keep the top tier inside the commission ceiling. Tiers should be reachable - if no realistic partner can hit tier 2, the ladder is decoration.

### 6. Produce the Recruiting Plan

Identify which archetypes fit the product, then build a real target list:

- **Content and SEO publishers** ranking for the category's comparison and "best X" terms
- **Creators and newsletters** with audience overlap
- **Agencies and consultants** already implementing adjacent tools
- **Complementary SaaS** with shared customers and no overlap
- **Community leaders** in relevant forums, Slacks, and Discords
- **Existing power users** - usually the highest-converting and most overlooked segment

For each target, provide: name, why they fit, audience size and overlap estimate, existing monetization, likely objection, and a personalized outreach angle. Then draft the outreach sequence with a first touch that leads with partner value, not program mechanics.

### 7. Set Fraud Controls

Define detection and response before launch, not after the first bad payout:

- **Cookie stuffing**: abnormal click-to-conversion ratios, impression-to-click anomalies
- **Trademark bidding**: automated SERP monitoring on brand terms
- **Self-dealing**: IP, device, payment-instrument, and address matching between partner and referred accounts
- **Incentivized or bot traffic**: conversion quality by partner, retention of referred cohorts vs. baseline
- **Coupon leakage**: partner codes posted to public aggregators
- **Response ladder**: hold, investigate, clawback, terminate - with written notice at each step

Add a standing rule: review the retention curve of each partner's referred cohort. A partner whose customers churn at 3x baseline is a cost center regardless of signup volume.

### 8. Specify Tracking and Tooling

Recommend based on the user's stack, not in the abstract:

- **Stripe-based SaaS**: Rewardful, Tolt, or PartnerStack depending on scale and whether partner tiers need managing
- **Shopify / ecommerce**: Refersion, GoAffPro, or the native Shopify Collabs path
- **Enterprise / multi-motion**: PartnerStack, Impact, or a custom build on internal attribution
- **Custom**: server-side attribution on the billing event, not client-side pixels

Whatever the choice, require: refund and chargeback reconciliation, per-partner cohort retention reporting, and a payout audit trail.

### 9. Write the Launch Sequence

Phase it with explicit decision gates:

- **Phase 1 - Private beta (weeks 1-4)**: 5-15 hand-picked partners, manual tracking acceptable, goal is to validate that the offer converts and the payout math holds
- **Phase 2 - Invite-only (weeks 5-10)**: 25-75 partners, tooling in place, terms finalized, goal is a repeatable onboarding motion
- **Phase 3 - Open or scaled (week 11+)**: public application with review, tier ladder live, goal is channel contribution against a target

Gate each phase on real metrics rather than time alone:

- Activation rate (partners driving 1+ conversion within 60 days) - a healthy program clears 20-30%
- Effective partner CAC vs. blended CAC
- Referred-cohort retention vs. baseline
- Revenue concentration - if one partner exceeds ~40% of program revenue, that is a dependency to manage
- Program contribution margin after payouts, tooling, and management time

## Output Format

Present the plan in this structure:

```markdown
# Affiliate Program Strategy: [Product]

## Economics Summary
| Input | Value | Source |
|---|---|---|
| ARPU / AOV | | |
| Gross margin | | |
| Churn | | |
| LTV | | |
| Current blended CAC | | |

## Commission Ceiling
[Step-by-step math with each intermediate number shown]

**Ceiling: $X or X%**
**Recommended: X-X%** - [reasoning, including cannibalization discount]

## Recommended Structure
- Model: [flat / percentage / hybrid]
- Duration: [one-time / recurring, capped at X months]
- Qualification event: [definition]
- Payout timing: [hold period and cadence]
- Rationale: [why this fits the pricing and retention shape]

## Partner Tiers
| Tier | Threshold | Rate | Benefits |
|---|---|---|---|

## Attribution Policy
[Each rule stated in partner-facing language, ready to paste into terms]

## Recruiting Plan
### Priority Partners
[Named targets with fit rationale, audience estimate, objection, and outreach angle]
### Outreach Sequence
[First touch, follow-up, and activation nudge]

## Fraud Controls
[Detection signal -> threshold -> response]

## Tracking Setup
[Platform recommendation and required reporting]

## 90-Day Launch Plan
[Phases with owners, deliverables, and numeric decision gates]

## Risks and Open Questions
[What could break this, and which inputs most need validation]
```

## Example

**User**: "Design an affiliate program for my $99/month project management SaaS. 88% gross margin, 3.5% monthly churn, current blended CAC is $420."

**Output** (abbreviated):

```
Commission Ceiling
  ARPU x margin       = $99 x 0.88          = $87.12/mo contribution
  LTV                 = $87.12 / 0.035      = $2,489
  Max spend at 3:1    = $2,489 / 3          = $830
  Less partner support overhead (~$60)      = $770 ceiling

Ceiling: $770 per customer
Recommended: 25% recurring for 12 months = $297 per customer

Why not higher: $297 sits at 39% of ceiling, leaving room for a 35%
top tier ($416) while staying well under the $770 line. Effective
partner CAC of $297 beats the $420 blended CAC, so this is a real
channel rather than a subsidy.

Why capped at 12 months: at 3.5% monthly churn the average customer
lasts ~28.6 months, so lifetime recurring at 25% carries $707 of
expected liability per customer - still inside the $770 ceiling, but it
consumes nearly all headroom for tier bumps and locks in a rate you
cannot lower without repricing existing partners.

Payback: because the commission is recurring rather than upfront, each
month nets $87.12 - $24.75 = $62.37, so partner-sourced customers are
cash-positive from month 1. The equivalent $297 one-time bounty would
instead take 3.4 months to pay back - worth preferring only if you want
the liability to end at a known date.
```

Followed by the tier ladder, attribution policy, a named target list of PM-tool review sites and operations newsletters, fraud controls, a Rewardful setup spec, and the phased launch plan.

## Tips for Best Results

- **Bring real numbers.** Margin and churn drive everything. Estimates are fine; say they are estimates.
- **Do not benchmark blind.** "Competitors pay 30%" says nothing about whether you can. Derive the ceiling first, then check the market rate as a constraint on competitiveness, not as the answer.
- **Recruit before you build.** Ten committed partners on a spreadsheet beat a polished portal with none. Validate the offer manually first.
- **Start lower than feels generous.** Raising a rate is a good-news email. Lowering it costs you your best partners.
- **Watch referred-cohort retention from day one.** Volume without retention is the most expensive failure mode in affiliate marketing.
- **Write the attribution rules before the first dispute.** Ambiguity resolved after the fact always costs trust.

## Common Use Cases

- Launching a SaaS affiliate program with margin-safe commission rates
- Repricing an existing program that is unprofitable at current payouts
- Diagnosing a program with high partner signups and near-zero activation
- Choosing between affiliate, referral, and reseller motions for a new product
- Drafting attribution and anti-fraud terms for a partner agreement
- Building a prioritized partner recruiting list with personalized outreach

## Related Use Cases

- Modeling LTV:CAC across all acquisition channels, not just partners
- Drafting the full partner agreement and program terms
- Designing a customer referral program (different economics: no professional partners, lower payouts, higher trust)
- Building partner onboarding and enablement material
- Setting up co-marketing with top-tier partners

## Notes and Caveats

- Commission ceilings assume current churn holds. If retention is improving, revisit the ceiling quarterly rather than locking a rate to stale data.
- Affiliate disclosure is legally required in many jurisdictions (FTC endorsement guides in the US, comparable rules elsewhere). Program terms should require it, and this skill will flag it - but it is not legal advice. Have counsel review the final agreement.
- Payout tax and reporting obligations vary by partner geography and volume. Confirm requirements with finance before scaling internationally.
