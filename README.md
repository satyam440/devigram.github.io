# Devigram Academy — Institutional Platform 3.0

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
1be969b0da44e436a21c664e8441f411b6cbe6be).
