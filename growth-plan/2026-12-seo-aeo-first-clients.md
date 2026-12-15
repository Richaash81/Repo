# SEO / AEO Audit + First-Clients Plan
**ADR AI Autopilot LLC** · adraiautopilot.com + thepicklerspulse.com · Audit date: Dec 15, 2026

> **Faith framing:** "Whatever you do, do it heartily, as to the Lord" — build it well, then trust God with the results and *go knock on the door*.

---

## 1. The honest truth (read this first)

| Site | SEO / AEO grade | What's really missing |
|---|---|---|
| adraiautopilot.com | **A-** (54 pages, 14 blog posts, FAQ schema, llms.txt, sitemap) | **Clients and proof.** Not SEO. |
| thepicklerspulse.com | **A-** (1,028 pages, FAQ + Dataset schema, llms.txt) | One rule risk, one broken link, mismatched numbers. |

- Your sites are already better built than 95% of local agency sites.
- More SEO will **not** get your first client. SEO takes 6–12 months to pay. Outreach takes 2 weeks.
- Polishing the website is the safe thing to do. Calling a flight school owner is the scary thing to do. **The scary thing is the one that pays.** That is the fear of sales talking — name it and move past it.
- You already sold cars. This is easier: you are a pilot selling to pilots.

---

## 2. Fix list — ranked (do these once, ~1 hour total)

### Pickler's Pulse
| # | Problem | Why it matters | Fix |
|---|---|---|---|
| 1 | **Paddle pages use `AggregateRating` schema built from other reviewers' scores** (e.g. `/paddles/joola-hyperion-pro-v/`) | Google's review-snippet rules say do not aggregate ratings from other websites. Risk: a "spammy structured data" penalty that can strip rich results site-wide. | Remove only the hidden `aggregateRating` from the Product schema. The visible Pulse Score, reviewers and source links stay exactly as they are. Later, add stars built **only** from Players' Pulse owner ratings (10+), which Google allows. |
| 2 | Broken link `/brands/bread-butter/` → **404** (homepage links to it) | Wasted link, looks sloppy to Google. | Point the link to `/brands/bread-and-butter/` (or add a redirect). |
| 3 | Numbers don't match: homepage says **298 lines / 40+ reviewers**; `/guide/` says **146 paddles / 20 reviewers** | AI answer engines trust consistent facts. Mismatches = less trust, fewer citations. | Either update `/guide/` numbers, or label them clearly: "Guide edition (Oct 2026): 146 paddles…" |
| 4 | `/how-we-score/`, `/about/`, `/guide/` have **no schema** | These are your trust pages. AI reads them. | Add `AboutPage` + `Organization` to About, `Article` to How We Score, `Product` + `Offer` ($14) to Guide (no ratings). |

### ADR AI Autopilot
| # | Problem | Why it matters | Fix |
|---|---|---|---|
| 1 | Homepage says **"Uptime 99.99%" and "Response Time 0.2s"** and "Why Local Businesses **Trust** ADR" — with no clients yet | Claims you can't prove hurt trust with owners **and** with AI engines. This is the one thing an honest pilot shouldn't fly with. | Replace with what's true today: "Call AVA right now: (919) 372-3999." That *is* your proof. |
| 2 | No reviews / case studies anywhere | #1 thing AI uses to decide who to recommend. | After client #1: get a written review + a one-page case study. (See Section 4.) |
| 3 | 13+ industries on the homepage | Spreads your authority thin. | Keep the pages, but lead the homepage with **Flight Schools**. That's your unfair advantage. |
| 4 | Google Business Profile not linked in schema `sameAs` | GBP is the #1 local signal. | If you have a GBP, add its link to `sameAs`. If not, create one (service-area business, no address shown). |
| 5 | Can't confirm Google Search Console is set up | You can't fix what you can't see. | Check search.google.com/search-console. If missing, add both sites (DNS verify in GoDaddy). |

### Copy-paste: prompt for Google AI Studio (applies all fixes)

```
I need SEO fixes on two websites I own. Make ONLY these changes. Do not change design, colors, or wording beyond what is listed. Show me each file you change.

SITE 1: thepicklerspulse.com
1. On every /paddles/ page, remove the "aggregateRating" property from the Product JSON-LD schema ONLY. Do NOT change the visible Pulse Score, reviewer list, source links, or any on-page content. Keep Product, Brand, name, image, and offers in the schema.
   Then: on any paddle page where Players' Pulse shows 10 or more verified owner ratings, add an "aggregateRating" built ONLY from those Players' Pulse ratings (ratingValue, ratingCount, bestRating 10, worstRating 0). Never use the reviewer-panel Pulse Score in aggregateRating.
2. Find every link to /brands/bread-butter/ and change it to /brands/bread-and-butter/. Also add a 301 redirect from /brands/bread-butter/ to /brands/bread-and-butter/.
3. On /guide/, make the paddle, brand, and reviewer counts match the homepage, OR label them as "Guide edition" counts with the edition date.
4. Add JSON-LD schema:
   - /about/: AboutPage + Organization (name "Pickler's Pulse", parentOrganization "ADR AI Autopilot LLC", url, logo, sameAs Facebook links).
   - /how-we-score/: Article (headline, author Organization, datePublished, dateModified).
   - /guide/: Product with Offer (price 14.00, priceCurrency USD, availability InStock). NO aggregateRating, NO review.

SITE 2: adraiautopilot.com
1. On the homepage, remove the "System Status: Online / Uptime 99.99% / Response Time 0.2s" block. Replace it with: "Don't take our word for it. Call AVA right now: (919) 372-3999."
2. Change the heading "Why Local Businesses Trust ADR AI Autopilot" to "Why Owners Choose ADR AI Autopilot".
3. In the homepage "Built For" section, move Flight Schools to the first position.
4. Add a short FAQPage JSON-LD block to the homepage with these 4 questions, answered from content already on the site: What does ADR AI Autopilot do? What is AVA? How much does AVA cost? What areas does ADR serve?
5. In the ProfessionalService schema "sameAs" array, add this Google Business Profile link: [PASTE GBP LINK HERE, or delete this line if none]
```

---

## 3. First clients — ADR (the ONE path)

**Target:** Independent flight schools and flying clubs. **Skip** big chains (ATP, Epic, universities) — they have call centers.

**Why this niche:** You're a 777 instructor. They will take your call. Nobody else selling AI can say that. And your "one school per airport" offer creates real urgency.

**Deadline you already set:** $249 founding setup ends **Dec 31, 2026** (16 days). Use it — it's true urgency, not a pressure trick. Consider extending it to Jan 31 so you can work it on your January Denver trips.

### Prospect list (verify each before you call — data came from directories)
| Area | School | Airport |
|---|---|---|
| Triangle NC | FlightGest Academy | RDU |
| Triangle NC | Raleigh Professional Flight School | RDU |
| Triangle NC | Elite Aircraft Services | RDU / TTA |
| Triangle NC | Raleigh Flying Club | RDU area |
| Triangle NC | Wings of Carolina Flying Club | TTA (Sanford) |
| Triangle NC | Skybound Aviation | TTA (Sanford) |
| Triangle NC | Total Flight Solutions | LHZ / TTA (confirm) |
| Denver | Flight Scholars | APA (Centennial) |
| Denver | Independence Aviation | APA / BJC |
| Denver | Acro Aviation | APA |
| Denver | Rocky Mountain Flight School | BJC (Broomfield) |
| Denver | Mcair Aviation | BJC |
| Denver | Vector Flight Training | EIK (Erie) |
| Denver | Mountain Air Aviation | Front Range |
| Denver | Front Range Flight School | CFO (Watkins) |

### The 3-step play (Denver trips only — 2–3 hrs/day)
1. **Day 1 — Secret shop (30 min).** Call 5 schools at 7 PM. Write down: answered? voicemail? called back? how fast? That is your free audit.
2. **Day 2 — Send the email** (below) with *their* result.
3. **Day 3–5 — Walk in.** You're already at APA/BJC-area. Wear the United lanyard. Ask for the owner or chief instructor. 10 minutes.

**Goal:** 15 contacts → 5 conversations → 1–2 Audit Runs ($499/mo). That's your first client.

### Copy-paste: email
```
Subject: I called [School Name] at 7 PM last night

Hi [Owner Name],

I'm Aash Richard — 777 instructor pilot with United, based out of the Denver training center.

Last night at [time] I called [School Name] the way a new student would. [It went to voicemail / no one called back / it rang out].

That caller is usually someone who just decided to learn to fly. Most of them call the next school on the list. One private-pilot student is worth about $16,500 to you.

I built AVA to fix exactly this. She answers every call 24/7 and books discovery flights right on the call. Don't take my word for it — call her yourself: (919) 372-3999.

I only work with one flight school per airport. Can I buy you a coffee this week and show you the numbers? 15 minutes.

Blue skies,
Aash Richard
ADR AI Autopilot
adraiautopilot.com/flight-schools
```

### Copy-paste: walk-in / phone opener
```
"Hi, I'm Aash — I fly the 777 for United and instruct at the Denver training center.
I'm not here to sell you a plane. Quick question: what happens when a new student calls you at 8 PM?
[Listen. Let them talk.]
I called a few schools last night after hours. Most went to voicemail. I built something that answers those calls and books the discovery flight.
Want to hear her? Call this number right now: (919) 372-3999.
[Let them call. Stay quiet.]
I only take one school per airport. If it's not paying for itself in 90 days, I'll tell you myself."
```

### Copy-paste: after they say yes (get proof for SEO/AEO)
```
Hi [Name], thank you for trusting me with [School Name]. Two small asks once AVA has been running 30 days:
1. Would you leave an honest Google review for ADR AI Autopilot? Here's the link: [GBP review link]
2. Can I share your results (calls answered, discovery flights booked) as a short case study on my site? I'll send it to you to approve first.
```

---

## 4. Pickler's Pulse — what "clients" means here

Pickler's Pulse makes money from **guide buyers ($14)**, **affiliate codes**, and later **brand partners**. Don't chase brands yet. One move:

- **Post one useful thing per week in pickleball Facebook groups** (yours: facebook.com/groups/thepicklerspulse + local Denver/Triangle groups). Answer questions like "is this paddle legal?" with a link to the legality tracker. No hard selling.
- Do the schema fix (#1) first — protect what you built.

**Honest call:** Your profile says Pickler's Pulse is "back burner, not started." It's actually 1,000+ pages and live. That's fine — but **don't let it eat Denver hours** until ADR has a paying client. Sky Crew and ADR come first.

---

## 5. Checklist

- [ ] Paste the AI Studio prompt → apply fixes (1 hour, Denver)
- [ ] Check Google Search Console for both sites
- [ ] Decide: extend $249 founding rate to Jan 31? (yes/no)
- [ ] Next Denver trip: secret-shop 5 schools at 7 PM
- [ ] Send 5 emails the next day
- [ ] Walk into 2 schools at APA/BJC
- [ ] Tell Jaylene about this plan (see below)

---

## 6. A word about Jaylene

You don't need to show her the whole business. Show her **this one plan** — one page, one goal: *one flight school client*. Ask her to pray over the first call with you. That turns your fear of disappointing her into a mission you share. If it works, she was part of it. If it doesn't, you didn't face it alone.

---

> **Legacy note:** Client #1 isn't about $499. It's proof — for you, for Jaylene, and one day for Gracen and Reuben — that income can be built outside the cockpit, honestly and on purpose.
>
> *"Commit your works to the Lord, and your thoughts will be established."* — Proverbs 16:3 (NKJV)

### Sources (prospect list)
- AeroCorner NC listings: https://aerocorner.com/flight-schools/north-carolina/
- AeroCorner Morrisville: https://aerocorner.com/flight-schools/north-carolina/morrisville/
- Wings of Carolina (AeroCorner): https://aerocorner.com/flight-schools/north-carolina/sanford/wings-of-carolina-flying-club/
- Skybound Aviation (AeroCorner): https://aerocorner.com/flight-schools/north-carolina/sanford/skybound-aviation/
- Raleigh Flying Club: https://theflyingengineer.com/listing/raleigh-flying-club/
- AeroCorner Denver: https://aerocorner.com/flight-schools/colorado/denver/
- Flying Magazine, best CO schools: https://www.flyingmag.com/best-flight-schools-colorado/
- Google review snippet guidelines: https://developers.google.com/search/docs/appearance/structured-data/review-snippet
