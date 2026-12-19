# Capability: Journal reviewer certificates

**Kind:** site page
**Status:** implemented
**Surface:** `/reviewing`, with a list on `/publications`

## Problem

Springer Nature reviewer certificates lived as A4 PDFs in `public/images/`. PDFs do not display as readable page images on the site, and the original filenames contain spaces.

## Capability

The site shows all five certificates as large portrait images. Each card names the journal and date from the certificate. A visitor can open a full-size view or the original PDF.

| Certificate | Date |
| --- | --- |
| The Journal of Supercomputing | 05 July 2024 |
| Cluster Computing | 03 September 2024 |
| Journal of Cloud Computing | 25 May 2026 |
| Scientific Reports | 27 July 2026 |
| The Journal of Supercomputing | 19 December 2026 |

Display images are JPEGs rendered from the PDFs at 160 dpi (1323 × 1871). The gallery uses two columns on desktop and one column below 760px so the journal name stays readable. Clicking a certificate opens a lightbox with previous/next, PDF, and close.

## Non-goals

- Rewriting the CV reviewer wording.
- Adding a top-nav item.
- Opening an IBM GitHub ticket: the project board token lacks `read:project`.
