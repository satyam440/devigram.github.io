# Devigram Academy — Institutional Platform 5.0

Production website: https://www.devigram.com/

## Deployment

The repository's GitHub Pages workflow publishes the tested static export in
`devigram-platform-release.zip`. The release includes editable Next.js
source, local image/font assets, automated tests, and `out/`.
The root index mirrors the exported homepage for repository browsing; the complete
website is deployed by GitHub Actions, not the legacy branch-root Pages build.

To modify the application, extract the release bundle, run `npm ci`,
`npm test`, and `npm run build` using Node.js 22+. Repackage the source and 
`out/` with the same release filename. The workflow validates and deploys it.

## Brand and content

Deep Purple #443075, Soft Lavender #BCA9FF, Electric Lime #D2DD27,
White #FFFFFF and Charcoal #333333. Asap (display), Manrope (body)
and JetBrains Mono (technical data) are locally hosted.

The 2027 planned implementation target is 300 admissions: 120 B.Tech CSE,
60 MBA, 60 BBA and 60 BCA. RIMT University awards degrees. Admission,
specializations, facilities access and career outcomes remain subject to
applicable institutional approval and eligibility.

## Photography and sources

- MoU ceremony photograph: supplied by Devigram Academy.
- Conceptual learning and research artwork: previously generated for Devigram
  Academy; not depictions of existing laboratories or research outputs.
- University lab, library, and classroom imagery: RIMT University official
  facilities page, https://rimt.ac.in/facilities/ (source credited on site).
- Official RIMT programme details: links on the individual programme pages.
- RIMT campus hostel information: https://rimt.ac.in/life-at-rimt/hostel-life-2/

## SEO / integrity

Canonical HTTPS URLs, page-specific metadata, sitemap.xml, robots.txt,
Organization and WebSite structured data. Admin and roadmap previews are
noindex. The readiness check and enquiry flows are interactive; the backend
CRM and authenticated production admin portal remain unconnected. No
guaranteed placement or fabricated institutional endorsement is represented.

Previous production release is recoverable through Git history (commit
04309325023ded8e3ff94dacd54881496f359dfa).

## Evidence and industry ecosystem
Google Cloud partner status is founder-declared; display the approved partner badge only once the exact Google-issued asset is supplied. Other named companies are examples of relevant technologies and career destinations, not verified hiring partners. Icons sourced from Simple Icons (v11.15 and v16.41) and SVG Logos via Iconify (v1.2.21); trademarks remain with their respective owners.

See REVIEW-PUBLISHING.md for the 10-industry/10-academic/10-student library publishing workflow and consent requirements. Authorized management users publish approved YouTube video URLs and verified LinkedIn profiles from the secure admin console. No video upload or testimonial content is fabricated.

## 2027 indicative tuition and scholarship update
Annual listed tuition: B.Tech CSE ₹395,000; MBA ₹375,000; BBA ₹285,000; BCA ₹200,000. Maximum programme-specific scholarships: ₹70,000; ₹75,000; ₹85,000 respectively. Effective annual tuition after a full award: ₹325,000; ₹300,000; ₹200,000. BCA unchanged. Annual award, approval and renewal must be confirmed in writing; listed rates are not represented as historical prices or approved MoU amendments.

- Programme development: proposed flagship B.Tech CSE AI & Machine Learning (SAS collaboration, Google Cloud and Microsoft certification pathways); Data Science & AI and IoT & AI under evaluation. Proposed BBA in AI & Data Science with SAS and MBA in Business Analytics & AI with KPMG. B.Sc. Biotechnology with proposed SAS integration is an interest-only page outside the 300-seat target. No fee, intake or credentials are represented as approved for the proposed biotechnology programme.

## Admission intelligence 5.0
- Secure dashboard: https://devigram-admission-intelligence.brightcarol1025.chatgpt.site/ (authorized account only).
- D1-backed enquiry capture, consent, idempotent receipts, contact deduplication, rate limiting, follow-up tracking, source aggregates, CSV export, audit trail, and three-category evidence publishing.
- Public API checks exact allowed production origins; protected operations require platform-issued identity and an environment allowlist. Do not add credentials to the repository.
- AI insight adapter: OPENAI_API_KEY and optionally OPENAI_MODEL; without authorization it explicitly uses deterministic rules. Only aggregate counts are provided to the model, never contact data or readiness responses.
- Official D-NAT, eligibility, university decision, payment, and formal admission remain with the agreed approval workflow. No payment gateway or automatic confirmation.
- Search Console ownership verification and sitemap submission require account access; the sitemap and metadata are published in the site.
