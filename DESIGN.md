# Apex 5280 Design Document

**This is the single source of truth for Apex 5280.** Decisions, plans and current facts are recorded here. New requests, bugs and ideas are [tickets](docs/agents/tickets.md). Other files in this repository hold supporting detail; if one disagrees with this document, this document wins.

_Last updated: 2026-12-30_

**Contents:** [How this works](#1-how-this-document-works) · [Business](#2-the-business) · [Current focus](#3-current-focus) · [Decision log](#4-decision-log) · [Offers](#5-offers) · [Customers and sales](#6-customers-and-sales) · [Community and partnerships](#7-community-and-partnerships) · [Product income](#8-product-income) · [Operations](#9-operations) · [Website](#10-website-and-systems) · [Idea register](#11-idea-register) · [Open questions](#12-open-questions) · [Conflicts](#13-conflicts-to-resolve) · [Supporting docs](#14-supporting-documents)

## 1. How this document works

1. **New request, bug or idea:** create a [ticket](docs/agents/tickets.md) with a goal, description and reason, even if it's rough.
2. **Decision made:** add it to the [decision log](#4-decision-log) with the next number, mark any older decision it overrides, then update the sections it affects.
3. **Idea dropped:** close its ticket with the reason. If it's in the idea register, mark it Dropped there and say why. Don't delete it.
4. **Too much detail:** put it in a supporting document, link it from here, and keep the summary here.
5. **IDs are permanent.** Don't reuse or renumber them.

| Status | Meaning |
|---|---|
| **Active** | Agreed and part of the current work |
| **Proposed** | Suggested, not agreed yet |
| **Later** | Worth keeping, waiting on something named |
| **Done** | Finished |
| **Dropped** | Decided against, with the reason |

## 2. The business

Apex 5280 sets up, tunes and builds custom racing simulators for homes and businesses on Colorado's Front Range.

- **Mission:** provide authentic, immersive custom racing simulators for businesses and home enthusiasts.
- **Vision:** become the premier provider of custom sim racing setups that connect virtual and real-world racing.
- **Brand:** high-performance, premium, precision-engineered.
- **Stage:** working toward the first paying client.

## 3. Current focus

**Goal: one paying client, a photographed job and a written review.**

Lead with rig setup visits. They need no inventory, are a small decision for the customer, and produce the photos and review that larger sales need. The week-by-week plan and message templates are in the [first client plan](docs/marketing/first_client_plan.md).

## 4. Decision log

**The newest decision wins.** If two decisions conflict, follow the one with the higher number. The log also overrides every other section of this document.

- Give each decision the next number. Never reuse or renumber.
- Don't rewrite or delete an old decision. Add a new one, say which it overrides, and update the old one's status.
- If only part of a decision is overridden, the rest still applies.
- Dates are when each decision was recorded in this repository.

**Next number: D-15.** Newest first.

| No. | Date | Decision | Overrides | Status |
|---|---|---|---|---|
| D-14 | 2026-12-30 | Every request, bug and idea is a ticket with a goal, description and reason, and every session works from a ticket. Tickets live in GitHub Issues. This document keeps decisions. | D-10, in part | In force |
| D-13 | 2026-12-30 | Keep a numbered decision log in this document. Newer decisions override older ones. | – | In force |
| D-12 | 2026-12-30 | Host one small in-person sim night a month. Leagues, a newsletter, Discord events and AI agents stay on hold. | D-03, in part | In force |
| D-11 | 2026-12-30 | Build partnerships with local car and racing clubs. Get involved before pitching. | – | In force |
| D-10 | 2026-12-30 | This document is the single source of truth. | – | Partly overridden by D-14 |
| D-09 | 2026-12-25 | A setup visit costs $249 for up to 3 hours. Travel is included in Denver metro and Boulder, and adds $50 for Fort Collins, Greeley or Colorado Springs. | – | In force |
| D-08 | 2026-12-25 | Never claim past builds, client numbers or years in business that aren't real. Answer honestly if asked. | – | In force |
| D-07 | 2026-12-25 | Operate as a professional, full-price service with no founding or launch discounts. | – | In force |
| D-06 | 2026-12-25 | Build a portable, entry or middle tier demo rig, starting from the rig we already have. Show it only as a demo, never as a customer build. | – | In force |
| D-05 | 2026-12-25 | "Starting at" prices include hardware and labor. The entry tier uses the customer's own PC or console. | – | In force |
| D-04 | 2026-12-25 | Serve Denver metro, Boulder, Fort Collins, Greeley and Colorado Springs. | – | In force |
| D-03 | 2026-12-24 | Hold off on leagues, a newsletter, Discord events and AI agents until there is an audience or customers. | – | Partly overridden by D-12 |
| D-02 | 2026-12-24 | Contact people directly before spending on ads or relying on search. | – | In force |
| D-01 | 2026-12-24 | Lead with rig setup and tuning. Home builds come second, business and venue work third. | – | In force |

## 5. Offers

### Services

| Offer | Customer | Price | Next step |
|---|---|---|---|
| Rig setup and tuning | Sim racers who already own gear | $249, see D-09 | Fixed-scope visit |
| Home simulator build | Enthusiasts who don't want to do the research | Itemized quote | Call, then proposal |
| Business and venue | Venues, dealerships, offices, clubs, training | Itemized quote | Site visit, then proposal |

### Build tiers

| Tier | Wheelbase | Displays | Notes |
|---|---|---|---|
| Entry-Level Pro | 8–12 Nm direct drive | Single ultrawide or 4K | Load cell pedals; customer's own PC or console |
| Competitive Enthusiast | 15–20 Nm direct drive | Triple 1440p or 4K | Heavy-duty chassis, premium pedals |
| Unlimited Motion | 25+ Nm direct drive | Triple 4K, plus VR | Motion, active pedals, tactile feedback |

- Full parts are in the [product specifications](docs/product_specs.md). Check them against current products and prices before quoting.
- The [North Star build](docs/north_star_build.md) is the no-compromise showcase, estimated at about $39,000. Use it as a talking point; don't buy hardware at that level for a demo.
- Take on work in order of difficulty: setup visits, single-screen builds, triples with a PC, then motion and multi-rig venues.

## 6. Customers and sales

1. A request arrives with project type, budget, timeline and source.
2. Reply the same day. The public promise is 24 hours.
3. Hold a 15-minute call.
4. Send a written quote with three options within two days.
5. Follow up on days 2, 5 and 12.
6. Take photos on the day of the job, ask for a review on day 3, and discuss upgrades or referrals on day 30.

**Weekly targets:** 25 people contacted, 5 conversations, 2 quote requests, 1 quote sent.

**Channels:** direct contact, local groups, club and karting events, marketplace listings, the website, and social media build videos. Tag every shared link so its source shows up in the quote request.

## 7. Community and partnerships

**Agreed approach (D-11, D-12):** join real-world clubs first, then host one small sim night a month. Get involved before pitching. The first asks below are suggestions, and the sim venue partnerships are still Proposed (I-14).

Researched 2026-12-29 from search results only. Confirm dates, contacts and terms with each group.

| Group | Why it fits | Proposed first ask | Contact status |
|---|---|---|---|
| [SCCA Colorado Region](https://www.coloradoscca.org/racing/) | Autocross, club racing, social events | Demo rig at a winter social | Not contacted |
| [BMW CCA Rocky Mountain](https://www.motorsportreg.com/events/rocky-mountain-bmw-fall-drivers-school-high-plains-raceway-cca-driving-schools-171158) | Driving schools at High Plains Raceway | Pre-school sim practice night | Not contacted |
| [Porsche Club, Rocky Mountain](https://www.motorsportreg.com/events/912-autocross-colorado-air-space-port-pca-rocky-mountain-516096) | Autocross; possible home build customers | Tech talk or home rig evening | Not contacted |
| [Rocky Mountain Vintage Racing](https://www.motorsportreg.com/events/2026-high-plains-may-classic-raceway-rocky-mountain-vintage-racing-466773) | Race weekends and driving school | Paddock demo | Not contacted |
| [Colorado Karting Tour](https://ckt.motorsportreg.com/events/ckt-2026-round-1-imi-motorsports-complex-colorado-karting-tour-187875) | Competitive karters and families | Race-day demo or class prize | Not contacted |
| [Peak Sim Racing](https://peaksimracing.com/) | 12-rig venue planned for South Broadway; opening not confirmed | Maintenance and home rig referrals | Not contacted |
| [Denver Racing Social](https://denverracingsocial.com/membership) | Sim clubhouses in Centennial and Lafayette | Host a meetup; swap referrals | Not contacted |
| [High Plains Raceway](https://www.rmpbs.org/blogs/outdoors/high-plains-raceway) | Owned by amateur racing clubs | Introductions to member clubs | Not contacted |
| [Lafayette Cars & Coffee](https://www.getoutgarage.com/events/cars-and-coffee/co/lafayette) | Local visibility, less targeted | Demo rig; confirm the date first | Not contacted |

**Monthly sim night (agreed, D-12).** Suggested format and working name: "Front Range Sim Racers, hosted by Apex 5280." One free night a month with one car, one track and a hot-lap board. Collect contact details with permission. Consider a league once about 15 people attend regularly. Have liability insurance and a waiver before any public demo.

## 8. Product income

**Proposed approach:** charge for design, assembly and tuning, and treat commissions as a bonus. At 5%, $3,000 of parts earns $150, less than one setup visit.

| Program | Terms found 2026-12-29 (confirm before applying) | Status |
|---|---|---|
| [Trak Racer affiliate](https://trakracer.com/pages/affiliates) | 5%; no self-referrals | Not applied |
| [MOZA affiliate](https://affiliate.mozaracing.com/) | Up to 5%, paid 60–100 days after the order | Not applied |
| [Trak Racer reseller](https://trakracer.com/pages/become-a-reseller) | Business plan and sim experience required | Not applied |
| [Simucube reseller](https://simucube.com/en-us/become-a-simucube-reseller/) | Dedicated staff, budget and working demo rig required | Not applied |

**Proposed rules:** clients order through affiliate links themselves; we never buy their parts through our own link. Tell clients whenever we earn a commission. Reselling needs a dealer account, and the sales tax requirements must be checked first.

## 9. Operations

**Build process:** consultation, ordering, pre-assembly and fabrication, wiring and mounting, software and tuning, testing, delivery and handover.

**Apex Guarantee:** a human response within 24 hours, a free 30-minute walkthrough with each new rig or major upgrade, help with warranty claims, and local hands-on support in Colorado. See the [feedback guidelines](docs/operations/customer_feedback_guidelines.md).

**Still undefined:** suppliers, fabrication partners, warranty terms, maintenance schedules and delivery protocols.

## 10. Website and systems

- **Site:** [apex5280.racing](https://apex5280.racing), with pages for `/rig-setup`, `/home-simulators` and `/business`.
- **Code:** [speed-builds-hub](https://github.com/kurtisbu/speed-builds-hub), recorded as moving from Lovable to Netlify.
- **Job:** back up direct conversations and capture quote requests, which arrive by email.

## 11. Idea register

Ideas recorded before tickets began (D-14). Don't add rows; create a [ticket](docs/agents/tickets.md) for anything new. When one of these is taken up, create a ticket and link it in the notes.

| ID | Idea | Status | Notes or trigger |
|---|---|---|---|
| **Sales and marketing** | | | |
| I-01 | Rig setup and tuning visits | Active | D-01, D-09 |
| I-02 | Home simulator builds | Active | Second priority |
| I-03 | Business and venue installs | Active | Third priority |
| I-04 | Portable demo rig | Active | D-06 |
| I-05 | Google Business Profile | Active | Week 1 of the first client plan |
| I-06 | Referrals from karting tracks and PC repair shops | Active | Week 3 of the first client plan |
| I-07 | Local marketplace listings | Active | Week 3 of the first client plan |
| I-08 | Small search ad test | Later | Once direct contact produces calls |
| I-09 | Build videos and "Sim-Build Spotlight" posts | Later | Needs real builds; drafts in [marketing](docs/marketing.md) |
| I-10 | Email newsletter | Later | Needs an audience; topics in [marketing](docs/marketing.md) |
| I-11 | Client showcase stories | Later | Needs a client and their permission |
| I-12 | Showroom or pop-up events | Later | Needs a demo rig and insurance |
| **Community and partnerships** | | | |
| I-13 | Partner with local car and racing clubs | Active | D-11, section 7 |
| I-14 | Partner with sim venues on maintenance and referrals | Proposed | Section 7 |
| I-15 | Front Range Sim Racers monthly night | Active | D-12; name, venue and date not set (Q-09) |
| I-16 | Club vs. club sim challenge | Proposed | Needs I-15 and interested clubs |
| I-17 | Sponsor a local racing series or karting track | Later | Needs revenue |
| I-18 | [Apex 5280 League seasons](docs/community/league_seasons.md) | Later | About 15 regulars (proposed trigger) |
| I-19 | [Time Trial Tuesdays](docs/community/discord_announcements.md) on Discord | Later | Needs an active Discord |
| I-20 | [Open Rig Nights](docs/community/discord_announcements.md) | Later | Needs a venue, rigs and insurance |
| **Products and income** | | | |
| I-21 | Affiliate commissions on parts | Proposed | Section 8 |
| I-22 | Dealer or reseller accounts | Proposed | After a few builds |
| I-23 | North Star showcase build | Later | Needs a client to fund it |
| I-24 | Custom brackets, dashboards and vinyl wraps | Later | Needs a fabrication partner |
| I-25 | Apex 5280 merchandise | Later | Mentioned as a customer thank-you |
| **Operations and automation** | | | |
| I-26 | [New driver onboarding guide](docs/community/new_driver_onboarding.md) | Later | Drafted; revise before the first home build |
| I-27 | [Sales and quoting agent](docs/ai_agents/sales_quoting_agent.md) | Later | D-03 |
| I-28 | [Logistics and procurement agent](docs/ai_agents/logistics_procurement_agent.md) | Later | D-03 |
| I-29 | [Marketing and community agent](docs/ai_agents/marketing_community_agent.md) | Later | D-03 |
| I-30 | [Support and concierge agent](docs/ai_agents/support_concierge_agent.md) | Later | D-03 |
| **Dropped** | | | |
| I-31 | Founding client discount | Dropped | Replaced by full-price positioning, D-07 |

## 12. Open questions

| ID | Question | Needed before |
|---|---|---|
| Q-01 | What are the deposit terms? Suggested: hardware is paid for before it's ordered. | First home build quote |
| Q-02 | What does each tier really cost, including tax and shipping? | First home build quote |
| Q-03 | Are registration, sales tax, liability insurance and a service agreement in place? | First paid job |
| Q-04 | Do we also agree to sim venue partnerships (I-14) and a club vs. club challenge (I-16)? Club partnerships and the sim night were agreed in D-11 and D-12. | Venue outreach |
| Q-05 | Do we agree to the affiliate and dealer approach (I-21, I-22)? | Applying |
| Q-06 | What are our warranty terms, separate from the manufacturers'? | First home build |
| Q-07 | Who are our local competitors and how do we compare? | Business and venue outreach |
| Q-08 | Could customers confuse us with [Apex Sim Racing](https://www.apexsimracing.com/), a US sim gear dealer? | Wider marketing |
| Q-09 | What are the sim night's name, venue, date and rigs, and are insurance and a waiver ready? | Announcing the first night |

## 13. Conflicts to resolve

Older documents disagree with current decisions or with each other. Don't publish the affected text until it's fixed.

| ID | Conflict | Where |
|---|---|---|
| C-01 | Support email uses `apex5280.com`, but the site is `apex5280.racing`. | [Onboarding guide](docs/community/new_driver_onboarding.md) |
| C-02 | Drafts describe a Thornton shop with flagship rigs. The first client plan leaves open whether there's a storefront. | [Discord drafts](docs/community/discord_announcements.md), [feedback guidelines](docs/operations/customer_feedback_guidelines.md) |
| C-03 | Social copy implies an established record and client base, which conflicts with D-08. | [Marketing](docs/marketing.md) |
| C-04 | The guarantee promises a human response, but the support agent is described as the first line of support. | [Feedback guidelines](docs/operations/customer_feedback_guidelines.md), [support agent](docs/ai_agents/support_concierge_agent.md) |
| C-05 | Marketing says the site is built with Lovable; the README says it's moving to Netlify. | [Marketing](docs/marketing.md) |

## 14. Supporting documents

| Area | Documents |
|---|---|
| Strategy | [Business plan](docs/business_plan.md) |
| Sales and marketing | [First client plan](docs/marketing/first_client_plan.md), [marketing](docs/marketing.md) |
| Products | [Specifications](docs/product_specs.md), [North Star build](docs/north_star_build.md) |
| Operations | [Operations](docs/operations.md), [feedback guidelines](docs/operations/customer_feedback_guidelines.md) |
| Community | [Discord drafts](docs/community/discord_announcements.md), [league seasons](docs/community/league_seasons.md), [onboarding guide](docs/community/new_driver_onboarding.md) |
| AI agents | [Sales](docs/ai_agents/sales_quoting_agent.md), [logistics](docs/ai_agents/logistics_procurement_agent.md), [marketing](docs/ai_agents/marketing_community_agent.md), [support](docs/ai_agents/support_concierge_agent.md) |
