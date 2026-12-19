# Progress

## 2026-12-19 — Journal reviewer certificates

**Status:** committed for GitHub Pages deploy

- Added `/reviewing` with all five Springer Nature reviewer certificates as large portrait images, plus a lightbox and PDF links.
- Rendered the source PDFs to 160 dpi JPEGs in `public/images/reviewer-certificates/` so the journal names stay readable.
- Listed the certificates on `/publications` and linked them from About, Books, and the homepage Publications card.
- IBM GitHub work item not created: the token cannot read project 3 (`read:project` missing).

## 2026-11-17 — Removed the Topics section

**Status:** built locally (`npm run build`), not committed

- Deleted `topics/index.md` and `topics/quantum.md`: a one-card hub leading to a one-post list, with an unstyled heading and a stale "draft" note.
- Removed the Topics nav item (`.vitepress/config.mts`), the homepage "Elsewhere" card, and the Topics sentence in `blog/index.md`.
- `2026-07-10-quantum-superposition.md` stays as a regular post; dropped its 404 Entanglement nav link and the Related panel (entanglement, gates, measurement posts never existed). The Topic Studio components are unchanged.

## 2026-11-17 — Homepage latest books grid

**Status:** built and checked locally, not committed

- `FeatureBook.vue` now shows three cards under a "Latest books" header with an "All books →" link: Accountable Knowledge Architecture (Leanpub 2026), Recent Trends in Continuous Time Series (Springer 2026), Emergence of Agentic AI (Leanpub 2025). New `.feature-book-grid` styles; the grid stacks to one column below 900px. `.feature-card` is kept for the blog post that uses it.
- The homepage "Elsewhere" Books card now says four titles, matching `book.md`.
- Recent writing on the homepage shows six posts (was four) with a `post-list--home` variant: date in a left column, themes as a brand-coloured eyebrow, whole row clickable with a hover highlight. Topic pages that use `PostList` keep the original list look.

## 2026-11-17 — Blog index redesign

**Status:** built and checked locally, not committed

- New `BlogIndex.vue` on `/blog/`: theme filter chips with counts, latest post as a featured card, the rest grouped by month with the date in a left column.
- Raw tags (30+ variants, some misspelt) are mapped to five themes in `.vitepress/theme/post-themes.ts`; posts with only `agentic-ai` fall back to Agent architecture. Post frontmatter unchanged.
- `PostList` (home page, topic pages) now shows themes instead of the raw uppercase tag line.

## 2026-11-17 — Accountable knowledge in action blog

**Status:** drafted, references verified, `vitepress build` passes

- Wrote `blog/posts/2026-11-17-what-engineering-and-support-figured-out.md` from the author's text, kept her prose and added headings, TL;DR, pull quotes and an aside for the book approach.
- Added published evidence where each claim is made, so the argument does not rest on opinion alone. References are grouped as peer-reviewed, working papers / preprints, and books / standards / regulation.
- Checked every DOI against Crossref and every arXiv ID against the arXiv API; publisher pages that block scripts are linked by DOI.
- Highlighted the book: TL;DR bullet, a closing `feature-card` (new `.feature-card.is-text-only` modifier, no cover yet), and two Chapter 2 slides: Figure 1 AKU/KCP/KCEP (`public/figures/akai-aku-kcp-kcep.png`) after the book aside, Figure 2 seven principles (`public/figures/akai-seven-principles.png`) after the book card.
- Added "What accountable knowledge means" (definition and seven characteristics, condensed from UKF-Book `manuscript/v2/chapter01.md`) and a table mapping each characteristic to software engineering and customer support practice.
- Parts I and II now introduce the seven characteristic words up front and recap them at the end of each part, so readers recognise them before the Part III definition. Part titles reworded to say each field had already prepared its knowledge.
- Software case study: Figure 1 lifecycle diagram (`public/figures/software-lifecycle-knowledge.png`) in "The knowledge that matters keeps changing"; book slides renumbered to Figures 2 and 3.
- Rewrote Parts I and II shorter and in the author's voice (~1,520 to ~1,030 words). Part I now follows a hypothetical engineer, Maya, through one day on one ticket; each moment surfaces one of the seven characteristics. The Medium-derived anecdote (war rooms, "Can you prove it?") was removed at the author's request.
- Support case study: Figure 2 (`public/figures/support-conversation-knowledge.png`) after the contextual / on-demand paragraph in Part II. Final order: 1 software lifecycle, 2 support conversation, 3 AKU/KCP/KCEP, 4 seven principles.
- Replaced the characteristics × field table with the author's "What makes knowledge usable for an agent?" image as Figure 3 (`public/figures/akai-seven-characteristics.jpg`); book slides are now Figures 4 and 5. Book card now has the Leanpub cover (`public/books/accountable-knowledge-architecture-cover.png`), subtitle, authors as printed on the cover, and a Leanpub button; every mention of the title links to https://leanpub.com/accountable-knowledge-architecture-for-ai. Removed the "A day in Maya's life" heading; Maya's narrative opens Part I directly.
- Added the book to `book.md` as the first, "Latest book" entry (cover, Leanpub button, About / Who it's for / What it covers, taken from the Leanpub description and table of contents). Page intro now says four titles; the Springer book is no longer marked latest. Homepage `FeatureBook` still promotes the Springer book.
- Reframed Part II as "A support centre is already a knowledge service": a support centre can largely be mimicked by an agent on an accountable-knowledge RAG service, which needs on-demand plus the other six characteristics; mature support already had that knowledge, which is why the industry shows clear gains. The double charge stays only as the on-demand example with Figure 2.
- Added the call to action: other industries must invest time and effort to transform their knowledge into accountable knowledge before they can enable accountable knowledge in action (TL;DR bullet, end of "Elsewhere, the connections live in people", and "Where to begin").
- IBM GitHub work item not created: this repository is on github.com (same as earlier blog sessions).

## 2026-09-22 — Blog scientific diagram skill

**Status:** skill renamed and the layered example renders

- Skill is `blog-scientific-diagram` at `.cursor/skills/blog-scientific-diagram/`. It draws scientific diagrams for posts, not a post-mortem sequence as the main figure.
- Default figure is a layered explanatory diagram (bands, chips, downward arrows, optional return), in the style of the Secure AI reference architecture.
- Sequence layout remains for a post whose claim is the order of an exchange.
- IBM GitHub ticket was not opened: this repository is on github.com.

## 2026-09-22 — Personal agentic harness blog

**Status:** shortened and locally verified (`localhost:5174`)

- Wrote `blog/posts/2026-09-22-the-prompt-is-not-the-system.md`, then cut the restated diagrams, principle grid, and closing disclaimers.
- Added two skill-rendered figures: `public/figures/personal-agentic-harness.svg` (high-level loop) and `public/figures/skill-mcp-verification.svg` (skill / MCP / acceptance). Specs live in `blog/figures/`.
- Recorded the harness as a capability, not an implementation: `.governance/capability/personal-agentic-harness.md`.
- Added principles 7–11 (repository as record, skill vs MCP, independent verification, constraints graduate into checks, scaffolding may be deleted).
- Grounded vendor claims in the February 2026 Codex harness essay, current Cursor docs, OpenAI skill docs, and Spec Kit’s specify-to-converge and idea-assessment flows.
- Did not implement the skill/workflow tree. The post says so.

## 2026-09-18 — Regulatory Drift Containment Protocol (RDCP) blog

**Status:** drafted and locally verified (VitePress `localhost:5174`)

- Wrote long-form post `blog/posts/2026-09-18-regulatory-drift-containment.md`.
- Grouped the twelve innovation steps into measure / prove / gate / fleet-restore rather than a numbered laundry list.
- Corrected three technical overclaims from the idea note in the prose itself:
  - the budget is *relative* entropy (KL), not Shannon entropy;
  - Markov's inequality is an early-warning bound, not a no-false-negative detector;
  - exponential decay applies to the path ledger, not to live KL against \(P_0\).
- IBM GitHub ticket for `workitem_2026` and project board add were not created: the user skipped the approval prompt for opening an external issue.

## Next

- Local render checked: MathJax, four mermaid figures, Vue blocks, blog index, and homepage recent-writing list.
- Publish / commit only if requested.
- IBM GitHub ticket was not created (approval skipped).
