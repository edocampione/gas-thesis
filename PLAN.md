# Thesis plan

**Working title:** Who pays for insurance in natural gas markets? Risk premia, fundamentals and
the LNG link between Henry Hub and TTF

University of Geneva, GSEM - Master of Science in Commodity Trading. Supervisor: Prof. John Gault.
Harvard author-year references. Argument and numbers: `docs/thesis_argument.md` (claims C-ids)
and `docs/findings_log.md` (findings F-ids). This file is the writing plan only.

## Format rules (university guidelines)

* 50-70 pages **excluding appendices** (penalty below 50). Target 58-62 so cuts are possible.
* Times (TeX Gyre Termes / newtx), 12 pt, 1.5 line spacing, numbered pages - set in `preamble.tex`.
* Required parts: title page (student, supervisor, master's title, Faculty logo), table of contents,
  introduction / executive summary with purpose, statement of the problem, theoretical framework
  and literature review, methodology, analysis and discussion, conclusions / recommendations /
  actions, bibliography, appendices. Each has its own chapter or front-matter page below, with the
  guideline's wording in the heading so a grader can tick it off.
* Individual work. **Check the university's AI-use policy before drafting**; appendix D holds a
  disclosure statement if one is required.

## Grading weights and what they mean for the write-up

| Criterion | Weight | Where it is earned |
|---|---|---|
| Methodology | 20% | Ch. 4 (one design per question, tests stated before results), robustness in every results chapter, App. B |
| Use of theories | 20% | Ch. 3 sets four theories; every results chapter opens with the prediction it tests and ch. 9 closes the loop |
| Recommendations for implementation | 20% | Ch. 10: concrete actions per user (consumer, European buyer, trader), with a monitoring dashboard |
| Feasibility | 20% | Ch. 10: costs, capital and drawdowns, liquidity, data needed, who can do it, what can go wrong |
| Consistency of argument | 10% | One question, one thread: "who pays for insurance, and when do fundamentals decide it" |
| Presentation | 10% | Generated tables and figures, consistent notation, footnotes for detail, glossary |

40% sits in recommendations and feasibility: ch. 10 is a full chapter, not a closing paragraph.

## Chapter plan and page budget

| # | File | Guideline part | Content | Sources | Pages |
|---|---|---|---|---|---|
| - | `frontmatter/titlepage.tex` | Title page | Logo, title, student, supervisor, master, date | - | 1* |
| - | `frontmatter/abstract.tex` | - | 250-word abstract | all | 1* |
| - | ToC, lists of figures / tables, abbreviations | Table of contents | generated | - | 3* |
| 1 | `chapters/01_introduction.tex` | Introduction / executive summary, purpose | Motivation (2021-22, 2026 shock), purpose, key findings in brief, contribution, roadmap | thesis_argument §0-1 | 5 |
| 2 | `chapters/02_problem.tex` | Statement of the problem | Main question, five sub-questions, hypotheses H1-H6 stated as testable claims, scope | §0, C-table | 3 |
| 3 | `chapters/03_theory_literature.tex` | Theoretical framework, literature | Normal backwardation / hedging pressure; theory of storage; risk premia as insurance (demand risk, skew); variance premia; spread options and LNG; gas price dynamics; oil benchmark (Bouchouev, cited); gap this thesis fills | §7 literature map | 9 |
| 4 | `chapters/04_methodology.tex` | Methodology | Markets and data collection (Vision, CFTC/ICE COT, EIA, AGSI+, NOAA, ERA5); return construction and roll; predictive regressions with HAC errors; option measures (skew, exercise test, delta-hedged VRP); spread-option valuation; hedging comparison; robustness policy | F-entries' data lines, data/README | 7 |
| 5 | `chapters/05_futures_premium.tex` | Analysis | Is there a premium and which way: HH roll premium, TTF signature; curve location (winter tilt); fundamentals: storage and weather in HH vs TTF (state-dependent TTF premium) | F03, F07, F13, F15; C1-C3, C12, C22, C23, C27, C28 | 9 |
| 6 | `chapters/06_who_holds_risk.tex` | Analysis | COT positioning; hedging-pressure tests; seasonal cycle; structural vs dynamic | F04-F06; C4-C6 | 4 |
| 7 | `chapters/07_options.tex` | Analysis | Skew by delivery month (HH winter calls, TTF all year since 2021, oil puts as benchmark); implied vs realised exercise; variance premium HH vs TTF; storage and skew | F01, F02, F08, F14, F13/F15 (H3); C7, C11, C18, C24-C26 | 8 |
| 8 | `chapters/08_lng_link.tex` | Analysis | LNG contract as a spread option; regimes; export capacity as a cap; 2026 shock as out-of-sample test; no LNG footprint in HH COT | F09, F10, F12; C13-C17, C21 | 6 |
| 9 | `chapters/09_discussion.tex` | Discussion of results | A theory of gas risk premia: who needs insurance, where it is paid (forwards vs options), when fundamentals decide it (US constant vs EU state-dependent); objections and limitations | §4 mechanisms, §5 objections, §6 | 5 |
| 10 | `chapters/10_recommendations.tex` | Recommendations, actions, feasibility | Consumer hedging policy (swap vs calls vs collars, by budget tolerance); European buyer (HH-linked LNG as insurance); trader (when to be short futures / short TTF vol, capital rules); storage-state monitoring; feasibility table (cost, capital, liquidity, data, governance, risks) | F11, F14, F15, C10, C19, C20; §2 | 8 |
| 11 | `chapters/11_conclusion.tex` | Conclusions | Answers to each sub-question, contribution, limits, further research | all | 2 |
| - | `refs.bib` | Bibliography | Harvard (natbib + agsm) | §7 | 3* |
| A-D | `appendices/` | Appendices | A data sources and raw data; B robustness tables; C reproducibility (repo, notebooks, tests); D AI-use statement if required | data/README, notebooks | * |

Body total about 66 pages including figures and tables (* = not counted). Cut to ~60 in revision.

## Workflow

1. **Outline review** (next step): agree headings, hypotheses and figure list per chapter.
2. **Generated assets.** Notebooks export the tables (`df.to_latex()`) and figures (PDF) used in
   the text into `thesis/tables/` and `thesis/figures/`, so the numbers cannot drift from the
   analysis. Numbers quoted in prose are checked against `findings_log.md`.
3. **Bibliography first.** Build `refs.bib` from the literature map; **every entry is verified
   against the source** (entries marked `VERIFY` are from memory) before it is cited.
4. **Draft order:** ch. 4 (methodology) and ch. 5-8 (results) first, they are mostly settled; then
   ch. 3 (theory), ch. 9-10 (discussion, recommendations), then ch. 1-2 and 11 last.
5. **Review passes per chapter:** numbers vs findings log; "what not to claim" list; consistency
   with the thread; formatting and page count.
6. Supervisor checkpoints: outline, then a full draft of ch. 5 and ch. 10.

## Build

Needs a TeX engine. Recommended: [Tectonic](https://tectonic-typesetting.github.io) (one
executable, no admin rights, fetches packages on first run, runs BibTeX itself):

    cd thesis
    tectonic main.tex          # writes main.pdf

Alternative: MiKTeX (per-user install) with `latexmk -pdf main.tex`. Build files are git-ignored.

## Logo

Save the official GSEM logo as **`thesis/figures/gsem_logo.pdf`** (vector, preferred) or
`thesis/figures/gsem_logo.png`. The title page picks up either and shows a placeholder box until
then.

## Open items

* GSEM logo file (see above).
* University AI-use policy (drafting vs editing; disclosure statement).
* Student name as it should appear on the title page; submission date.
* Supervisor's reply on the thesis question (sent 10-Dec-2026).
