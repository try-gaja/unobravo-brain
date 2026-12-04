---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-30 | company | business pages, about, method, press, FAQ, Spanish page | curl -sL raw HTML: Webflow, server-rendered; Firecrawl for business.unobravo.com and the HubSpot ebook page; Exa for press, interviews and the founder | the welfare platforms list on /business/welfare/piattaforme in curl and Firecrawl; LinkedIn as a data-provider record; podcasts as show notes only |
| 2026-11-30 | competitors | the three competitors' sites, Unobravo's comparison post, an impact report PDF | curl and pdftotext; Exa for press, funding and rivals' pages; Firecrawl search for EAPs | none |
| 2026-11-30 | audience | case studies, business FAQ, careers board | curl raw HTML, Teamtailor pages; Exa for press, founder posts and surveys | a Facebook post, SOURCE_NOT_AVAILABLE |
| 2026-11-30 | audience deep | union surveys, ASL and INAIL documents, job ads, trade press | Exa search and fetch; Firecrawl search and jobs_search; curl | Reddit threads by Firecrawl scrape and curl, an empty shell |
| 2026-11-30 | narrative | business pages, b2b landings, Meta and LinkedIn ad libraries | curl; Exa for Trustpilot, awards, the Burnout Report; Chrome for the ad libraries, after a 5 second wait | Playwright held by another chat |
| 2026-11-30 | voice | stylesheets, press kit zip, posts | curl and downloads into the scratchpad; Firecrawl branding as a cross-check; Exa snippets for LinkedIn posts | none |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
