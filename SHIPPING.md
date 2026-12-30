# Shipping Log

Dated ship checks for this site, newest first. This repository is public and served as-is, so keep credentials, private infrastructure details, and unannounced work out of this file.

## 2026-12-30: Ship check

Live version when the check ran: `a00a328`, built by GitHub Pages on 2026-12-29 and matching `main`. The copy, privacy, and FHJobSearch changes below went live the same day in pull requests 5 and 6; the replaced screenshots follow in a later pull request from the same branch.

| Check or target | Status | Version | Verified (UTC) | Notes |
|---|---|---|---|---|
| Code committed and pushed | Pass | `a00a328` | 2026-12-30 19:17 | Working tree clean; the only other remote branch is already merged |
| Structure checks | Pass | fixes branch | 2026-12-30 | `check-site.py`, `site.js` syntax, and JSON-LD all pass. There is no test suite, linter, or type-checker |
| Version and release tag | Skipped | - | - | The site is unversioned; the commit is the version |
| Dependency audit | Skipped | - | - | No packages |
| Secrets | Pass | - | 2026-12-30 19:17 | Pattern scan of the last 40 commits found no keys |
| Database migrations | Skipped | - | - | No database |
| Build and deploy | Pass | `a00a328` | 2026-12-30 19:17 | Latest Pages build is the head of `main` |
| Live site | Pass | `a00a328` | 2026-12-30 19:19 | Every page returns 200 and an unknown path returns 404. HTML matches the commit apart from Cloudflare's email obfuscation. All 153 referenced images load |
| Forms | Partly checked | `a00a328` | 2026-12-30 19:19 | The intake API answers the site's preflight, and page-view events return 200. No test form was submitted |
| Links | Pass | `a00a328` | 2026-12-30 19:17 | All internal and external links return 200 |
| Copy against the app stores | Fixed | fixes branch | 2026-12-30 | See the changes below |
| Screenshots | Fixed | fixes branch | 2026-12-30 | Eight images replaced or repaired; see below |
| SEO and metadata | Pass | - | 2026-12-30 | Titles, descriptions, canonicals, Open Graph tags, and sitemap present on every indexable page |
| Legal pages | Fixed | fixes branch | 2026-12-30 | Privacy policy brought in line with each product's published policy |

### Changes made

- `privacy.html`: updated the FHCams, FHBuildingSearch, Mydeas, BarCrawl, TableHop, CleanRecord.co, and Hospitality Intelligence Radar sections; described this website's own page-view records, Cloudflare Web Analytics, and SMS consent records.
- `apps.html`: added iPad to BarCrawl, TableHop, FHCams, FHNetworkMap, and FHBuildingSearch; described FHCams and FHWebCheck as the released versions work; completed the FHDarts game list; corrected LetterNook's former name; matched captions and alt text to their screenshots.
- Screenshots: all four TableHop images now show the current iPhone app; both CleanRecord.co images are fresh captures of the live pages; the header label on two FHWebCheck images is readable again.
- `site.js`: the stored SMS consent wording now matches the wording on the page exactly.
- `support.html`, `index.html`, `services.html`, `brand-standards.html`, `README.md`: corrected the list of apps answered on the support page, missing footer links, a missing skip link, and typos.
- `apps.html`, `index.html`, `support.html`, `privacy.html`: added FHJobSearch 1.0, which was on the App Store but missing from this site, with its icon and four screenshots of made-up jobs.

### Open items

- Midwest's route view shows the raw status `In_Progress`, as the released iPhone version (1.2) does. The label is fixed in the app's code, so retake the screenshot when that version ships. The office dashboard view also shows the Gmail setup prompt; retake it from a demo account with an inbox connected.
- When the next FHCams or FHWebCheck version is released, add its new features to `apps.html` and `privacy.html`.
- FHNetworkMap's Home Screen widget, per-network maps, and photo sync could not be confirmed against the App Store version.

### Rollback

The previous known-good version is `a00a328`. To roll back, revert the merge and push; GitHub Pages redeploys in about a minute, and Cloudflare can hold the old copy for up to ten minutes more.

```bash
git revert -m 1 <merge-commit> && git push
```

Omit `-m 1` if the pull request was squashed.
