# Journal reviewer certificates on the site

**Date:** 2026-12-19
**Status:** committed for GitHub Pages deploy

## Goal

Show all five Springer Nature journal reviewer certificates at a readable size.

## Sources

The certificates are the PDFs in `public/images/`:

- Reviewer Certificate 05 July 2024.pdf — The Journal of Supercomputing
- Reviewer Certificate 03 September 2024.pdf — Cluster Computing
- Reviewer Certificate 25 May 2026.pdf — Journal of Cloud Computing
- Reviewer Certificate 27 July 2026.pdf — Scientific Reports
- Reviewer Certificate 19 December 2026.pdf — The Journal of Supercomputing

Journal names and dates were taken from the certificate text, not from the filenames alone.

## Decisions

- PDFs stay as the downloadable originals. The page displays JPEG renders, because browsers do not present PDF pages as consistent images.
- Clean copies live in `public/images/reviewer-certificates/`.
- The visual gallery is `/reviewing`. `/publications` lists the five certificates and links there, so the publications page stays a list.
- About and Books keep the existing IEEE reviewer sentence and add a link to the certificates.
- Two-column desktop layout, one column on small screens. Click opens a lightbox.

## Open

- IBM GitHub work item was not created: the token cannot read project 3 (`read:project` missing).
