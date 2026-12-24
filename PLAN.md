# Thesis plan

**Working title:** Who pays for insurance in natural gas markets? Risk premia, fundamentals and
the LNG link between Henry Hub and TTF

**Main finding (agreed with the supervisor, 15-Dec-2026):** insurance against gas price spikes is
cheap in the US and dear in Europe, and US LNG export capacity decides which regime Europe is in.
Most of the thesis justifies and defends it; every other finding is supporting evidence, an
exception, or an application of the same method, and says who benefits.

**Supervisor's four goals (every chapter):** attract the reader; show the question matters; show
the answer is new and correct; show the method is valid (how insurance cost is measured, how
reliable the data are). Assume a reader new to the field. Each chapter opens with the step of the
main finding it supports and closes with who benefits.

University of Geneva, GSEM - Master of Science in Commodity Trading. Supervisor: Prof. John Gault.
Harvard author-year references. Argument and numbers: `docs/thesis_argument.md` (claims C-ids)
and `docs/findings_log.md` (findings F-ids). This file is the writing plan only.

## How the thesis is written (from 24-Dec-2026)

* **A story, not a list of results.** Every result is followed by *why* it happens (who hedges,
  what storage does, why the curve slopes, what theory predicts) and *what it means* (for the main
  finding and for someone hedging or trading gas). A paragraph that only reports numbers is
  unfinished.
* **Tone: Bouchouev's *Virtual Barrels*.** Intuition and physical mechanism first, numbers as
  support; plain explanatory prose; concrete images (a utility fixing its winter bill, a storage
  owner, a cargo that can sail or not); the occasional question to the reader. No bullet-point
  results in the body.
* **Curate the argument.** A thesis argues a case; it is not a seesaw of conflicting findings.
  Choose the findings that support the main finding and present them as strongly as the evidence
  allows. Detail and side results go to appendices (restored later) or are cut.
* **Caveats briefly, late, and never where the case is being made.** Each results chapter ends with
  one short robustness paragraph. The introduction and executive summary contain no caveat
  paragraphs. The main caveat (the 2021 switch coincides with Russian supply cuts) is answered once,
  in the discussion chapter, led by the evidence that answers it (2026 shock, LNG option timing).
  Gault requires exceptions to be stated; stating them is enough.
* **Economic size first.** Report what a result is worth and whether it is persistent and fits
  theory; give the statistical precision once, as a qualifier, never as the verdict.

## Chapter 6 story spine (cheap vs dear)

1. *Price certainty is paid for in both markets.* The curve charges the hedger through the roll
   every year (HH 86% of years, TTF 79%); the HH seller kept about 9% a year for 37 years; TTF in
   2016-2020 paid the same; since 2021 the crisis rally swamped the TTF total, which shows why only
   patient, well-financed sellers collect it. Theory: Keynes-Hicks reversed (consumers hedge), the
   theory of storage for the part of the roll that is carry.
2. *Each market insures its own season.* HH insures the winter (winter contracts lose; cold winters
   pay out). TTF insures the refill (spring-summer contracts lose in typical years; the shocks paid
   out on contracts delivered August-December). Figure 6.2 with medians.
3. *Protection against spikes is where they part.* Options: HH skew in winter only, TTF all year
   since 2021; the HH option seller earns nothing, the TTF seller about 0.55 after costs; the
   European tail is real (calls finish in the money more often than priced).
4. *Europe's price of insurance moves with storage.* Futures and options point opposite ways
   (Gorton-Hayashi-Rouwenhorst): with storage low, swaps are cheap and calls dear; with storage
   full, the reverse. Henry Hub shows neither, because US supply responds.
5. Caveats in one paragraph (TTF 2013-15, climate trend, assumed bid/ask); who benefits; summary.

What every chapter uses, mentions briefly or drops is in `docs/thesis_argument.md` section 5
(curation, 24-Dec-2026). Two additions still to make to ch. 6: HH net of storage news and weather
since 2009 (-4.4%, t -2.0) and TTF ex-crisis net of both (-7.2%, t -2.6).

Cut from ch. 6 (kept in `drafts/` or for the appendix): the climate-check table, the
exercise-probability table, the VRP-by-period table, the stale-marks paragraph (to ch. 4), the WTI
VRP footnote.

## Format rules (university guidelines)

* 50-70 pages **excluding appendices** (penalty below 50). Target 58-62 so cuts are possible.
* Standard typeface (Latin Modern, i.e. LaTeX's Computer Modern; chosen 23-Dec-2026 over Times),
  12 pt, 1.5 line spacing, numbered pages - set in `preamble.tex`. Title page laid out as a
  classic thesis cover: title, seal, author and institution, degree, supervisor, date.
* Required parts: title page (student, supervisor, master's title, Faculty logo), table of contents,
  introduction / executive summary with purpose, statement of the problem, theoretical framework
  and literature review, methodology, analysis and discussion, conclusions / recommendations /
  actions, bibliography, appendices. Each has its own chapter or front-matter page below, with the
  guideline's wording in the heading so a grader can tick it off.
* Individual work.

## Grading weights and what they mean for the write-up

| Criterion | Weight | Where it is earned |
|---|---|---|
| Methodology | 20% | Ch. 4 (how the cost of insurance is measured, data reliability), robustness in every results chapter, App. B |
| Use of theories | 20% | Ch. 3 primer and theory; each results chapter opens with the prediction it tests; ch. 8 closes the loop |
| Recommendations for implementation | 20% | Ch. 9: concrete actions per user (European and US buyers, LNG holders, traders by size, policy), monitoring dashboard |
| Feasibility | 20% | Ch. 9: costs, capital and drawdowns, physical assets, liquidity, data needed, who can do it, what can go wrong |
| Consistency of argument | 10% | One main finding; every chapter tied to one of its steps |
| Presentation | 10% | Generated tables and figures, plain-language definitions, consistent notation |

40% sits in recommendations and feasibility: ch. 9 is a full chapter, not a closing paragraph.

## Chapter plan and page budget

| # | File | Guideline part | Content | Sources | Pages |
|---|---|---|---|---|---|
| - | `frontmatter/titlepage.tex` | Title page | Logo, title, student, supervisor, master, date | - | 1* |
| - | `frontmatter/abstract.tex` | - | 250-word abstract | all | 1* |
| - | ToC, lists of figures / tables, abbreviations | Table of contents | generated | - | 3* |
| 1 | `chapters/01_introduction.tex` | Introduction / executive summary, purpose | **Done.** Hook, main finding, who uses it, how insurance cost is measured, summary by step, main caveat, contribution, roadmap | thesis_argument §0-2 | 6 |
| 2 | `chapters/02_problem.tex` | Statement of the problem | Stub. Question; main finding as hypothesis; one sub-hypothesis per step; tests and chapters; scope | §0, §4 | 3 |
| 3 | `chapters/03_background_theory.tex` | Theoretical framework, literature | Stub. Primer for a non-specialist; theory (backwardation, storage, insurance, variance premia, spread options); gas premia and integration literature; the gap | §11 literature | 10 |
| 4 | `chapters/04_methodology.tex` | Methodology | Stub. Measuring the cost of insurance; data and reliability; roll; regressions; option measures; LNG option; robustness policy | §3 | 7 |
| 5 | `chapters/05_who_buys.tex` | Analysis (step 1) | Stub. Consumers are the buyers: skew (HH winter, WTI benchmark), positioning, flows do not drive it | C11, C4, C8, C9, C18 (C5-C6 one sentence) | 4 |
| 6 | `chapters/06_cheap_vs_dear.tex` | Analysis (steps 2-3) | **Done (rewritten 24-Dec).** Story spine above: certainty paid in both, each market's season, spike protection cheap vs dear, Europe's storage timing, caveats, who benefits | C1-C3, C7, C12, C12b, C22-C28, C27b | 12 |
| 7 | `chapters/07_capacity.tex` | Analysis (step 4) | **Done (24-Dec).** Ceiling made of steel; cargo as call (2020 validation, physical link); two regimes; capacity cap (hockey stick, Freeport); 2021 switch across measures (tab:switch: tail, not certainty); 2026 test set in advance; robustness; who benefits. Russia caveat left to ch. 8 | C13-C16, C21, C25b | 8 |
| 8 | `chapters/08_discussion.tex` | Discussion of results | Stub. Mechanism; theory revisited; exceptions and alternatives (Russia, climate); limitations | §6, §8 | 5 |
| 9 | `chapters/09_recommendations.tex` | Recommendations, actions, feasibility | Stub. By user group incl. large vs small traders and policy; feasibility table; monitoring; implementation | C10, C19, C20, §7 | 8 |
| 10 | `chapters/10_conclusion.tex` | Conclusions | Stub. Main finding, caveat, users, further research | all | 2 |
| - | `refs.bib` | Bibliography | Harvard (natbib + agsm) | §7 | 3* |
| A-C | `drafts/appendices/` | Appendices | Left out of the initial submission (23-Dec-2026). A data sources and raw data; B robustness tables; C reproducibility. Restore steps in `main.tex` | data/README, notebooks | * |

Body total about 66 pages including figures and tables (* = not counted). Cut to ~60 in revision.

**Earlier drafts** (written before the main finding was fixed) are kept in `drafts/` as source
material; they are not compiled. Section numbers in `docs/thesis_argument.md` (§) refer to the
Dec-2026 version.

## Workflow

1. **Outline review** (next step): agree headings, hypotheses and figure list per chapter.
2. **Generated assets.** Notebooks export the tables (`df.to_latex()`) and figures (PDF) used in
   the text into `thesis/tables/` and `thesis/figures/`, so the numbers cannot drift from the
   analysis. Numbers quoted in prose are checked against `findings_log.md`.
3. **Bibliography first.** Build `refs.bib` from the literature map; **every entry is verified
   against the source** (entries marked `VERIFY` are from memory) before it is cited.
4. **Draft order (from 15-Dec-2026):** ch. 1, 6 and 7 done (1 and 6 sent to the supervisor
   first); then ch. 5 (who buys), reusing `drafts/`; ch. 4 (methodology) and ch. 3
   (primer, theory); ch. 9 (recommendations), ch. 8 (discussion); ch. 2 and 10 last.
5. **Review passes per chapter:** numbers vs findings log; "what not to claim" list; the four
   goals; opening (which step) and closing (who benefits); formatting and page count.
6. Supervisor checkpoints: introduction and ch. 6 first (requested 14-Dec), then a full draft.

## Build

Needs a TeX engine. Recommended: [Tectonic](https://tectonic-typesetting.github.io) (one
executable, no admin rights, fetches packages on first run, runs BibTeX itself):

    cd thesis
    tectonic main.tex          # writes main.pdf

Alternative: MiKTeX (per-user install) with `latexmk -pdf main.tex`. Build files are git-ignored.

## Logo

The official GSEM logo is `thesis/figures/gsem_logo.png` (added 23-Dec-2026). The title page uses
`figures/gsem_logo.pdf` instead if a vector version is ever added.

## Open items

* None on the title page (name "Edoardo R.J Campione", submission January 2027, set 23-Dec-2026).
