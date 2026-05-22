# FirstMover Context
**Updated:** 2026-03-12

## Identity
#FirstMover(TM) -- open badge standard for recognizing AI pioneers.
Created by Just In Time AI for the community, not just for jitai.co.
Repo: github.com/dstolts/FirstMover (public, dstolts account)
Local: c:\users\dstolts\code\Futures\FirstMover

## Two Tiers
- **Open badge**: Free, CC BY 4.0, self-claimed via GitHub PR. Assets in repo assets/open/
- **Certified badge**: $1,000 one-time, All Rights Reserved, reviewed by Just In Time AI. Assets gitignored (local only at c:\users\dstolts\code\Futures\FirstMover\assets\certified/ and c:\users\dstolts\code\Automation\.HUB\Brand\FirstMover\certified\)
- vCAIO clients get certified at no additional cost

## Brand
- Colors: Navy #1a2744, Gold #c8a960, White #ffffff
- Icon: planted flag on mound (claiming territory)
- TM: use #FirstMover(TM) in all materials. Federal trademark deferred until market traction
- Certified badge: gold outer ring + "CERTIFIED" text distinguishes from open

## Additive Attributes (composable, stacked on tiers)
- **Responsible AI**: Data privacy, transparency, bias mitigation, human oversight, security. Green badge accent.
- **Enterprise Ready**: Multi-model fallbacks, graceful degradation, SLA, SSO/RBAC, audit logging, compliance, data residency. Blue badge accent.
- Attributes evaluated during certification review or via separate review for existing entries.
- DB columns: responsible_ai (BIT), enterprise_ready (BIT), certified_date (DATETIME2)
- API: toPublicEntry() converts BIT to boolean, computes is_certified server-side
- PATCH /firstmover/admin/:id endpoint for updating attributes on approved entries

## Directory (4 entries)
1. #FirstMover Badge | Global | Open Standard | RA=Yes, ER=No
2. AI Boat Mechanic (www.AiBoatMechanic.com) | Industry | Marine Service | RA=Yes, ER=Yes
3. AI Field Support (www.AIFieldSupport.com) | Industry | Field Service | RA=Yes, ER=Yes
4. JitNeuro (jitneuro.ai) | Developer Tools | Global | RA=Yes, ER=No

## Certification Flow
1. Application form on jitai.co (company, URL, industry, gap, timing evidence)
2. Stripe payment ($1,000 one-time, non-refundable)
3. 20-min review call (Calendly)
4. Approved -> CERTIFIED-LICENSE.md signed -> directory listing -> assets delivered
5. Rejection -> rebuttal within 60 days with new evidence (no extra fee)
6. Dispute -> 30-day rebuttal for certifiee -> final determination -> revocation if false

## Governance Evolution
- Launch: Just In Time AI certifies
- At 10-20 certified members: transition to peer review

## Asset Inventory
Master brand folder: c:\users\dstolts\code\Automation\.HUB\Brand\FirstMover\
- open/ -- 6 PNGs (seal, seal-transparent, seal-small, minimal, dark, lockup)
- certified/ -- 4 PNGs (seal, minimal, dark, lockup) + preview 4-up
- originals/ -- 3 ChatGPT concept sheets
- favicon/ -- TBD (resize from minimal)
- webp/ -- TBD (convert from PNG)

GitHub repo assets: open/ has all 6; certified/ has preview only + README

## Repo Structure
README.md, LICENSE.md (CC BY 4.0), CERTIFIED-LICENSE.md (All Rights Reserved),
DIRECTORY.md, CERTIFIED.md, USAGE-GUIDE.md, .gitignore (excludes certified individuals),
assets/open/, assets/certified/ (preview only), examples/ (website, email, social)

## Pending Work
- SVG versions of badges (Canva/Figma)
- Favicon set (32x32, 180x180)
- WebP conversions
- Coming Soon badge variants: Responsible AI (green accent), Enterprise Ready (blue accent), Full Stack (combined)
- Sprint-FirstMover-CertAudit-001: certification review prompt/command (future sprint)

## Future Backlog Ideas

### FM-001: Fully Indexed #FirstMover Directory Site
**Status:** COMPLETE (Sprint-FirstMover-001 + Sprint-FirstMover-ResponsibleAI-001)
**Spec:** c:\users\dstolts\code\AIFS\AIFieldSupport-API\.ralph-tui\specs\Sprint-FirstMover-001.md
**Decision:** jitai.co IS the master. GitHub = badge assets + docs only. DIRECTORY.md = auto-exported snapshot.
**Open tier:** Lightweight review queue. Dan approves/rejects in batches. Not auto-approved.
**Scale target:** 50+ entries/week (PR workflow rejected as unscalable).
**Key features:**
- Submission form at jitai.co/firstmover/submit
- Dan's review queue at jitai.co/admin/firstmover
- Directory at jitai.co/firstmover/directory (filterable by industry, scope, tier)
- Canonical SEO page per entry at jitai.co/firstmover/[slug]
- AIFS-API microservice + Azure SQL (firstmover_entries table, Dan runs migration)
- 11 stories across AIFS-API + jitai
**Out of scope Phase 1:** Stripe for certified, AI search, sitemap, dispute UI

### FM-002: AI-Powered Search of First Movers and Technology
**Idea:** Layer an AI search interface on top of the indexed directory -- natural language queries like "who was first to use AI for marine diagnostics?" or "show me #AIPioneers in field service in the Southeast."
**Why:** Turns the directory from a list into a discovery engine. Positions Just In Time AI / Dan Stolts as the authority on AI adoption patterns across industries.
**Key features:**
- Natural language search over directory entries + their linked content
- Trend surfacing: "industries moving fastest on AI right now"
- "Who should I watch" recommendations by vertical
- Embed widget for external sites ("Powered by #FirstMover")
- Data moat: the more entries, the smarter the search
**Phase dependency:** Requires FM-001 (indexed site) + 50+ quality directory entries before AI search adds real value. Phase 3 feature.
**Stack consideration:** Claude API for search/synthesis, AIFieldSupport-API blog microservice pattern as reference, Azure SQL for structured storage of directory data.

### FM-003: #FirstMover Follower / #AIAdopter Recognition (Deferred)
**Idea:** A lower tier for companies that adopted AI early but were not strictly first in their market.
**Decision (2026-03-09):** Deferred. "Follower" has negative connotation. The open badge regional scope already handles edge cases. Revisit only after Phase 1 proves market demand. Better name if pursued: #AIAdopter.

## Brand Research
Legal/IP research doc: c:\users\dstolts\code\jitai\docs\legal\firstmover-brand-research-01.md
- #FirstMover: LOW-MODERATE risk. Keep as primary brand.
- #AIFirstMover: HIGH risk. Microsoft conflict. Do not use.
- #AIPioneer: VERY LOW risk. Use as secondary hashtag + identity designation.
- USPTO filing: ITU recommended. Class 41 + 35. Attorney needed. Est. $2,200-$3,600.
