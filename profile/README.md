<p align="center">
  <a href="https://fukuro.review/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Fukuro-AI/.github/main/profile/banner-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Fukuro-AI/.github/main/profile/banner-light.png" />
      <img alt="Fukurō AI Peer Review: Manage your research from first draft to publication. Pre-submission AI peer review and manuscript workspace for academic authors, built by a researcher." src="https://raw.githubusercontent.com/Fukuro-AI/.github/main/profile/banner-light.png" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://fukuro.review/">Fukurō AI Peer Review</a> ·
  <a href="https://fukuro.review/reviewer/">AI paper reviewer</a> ·
  <a href="https://fukuro.review/sample-reviews/">Sample review reports</a> ·
  <a href="https://fukuro.review/tools/">Free academic tools</a> ·
  <a href="https://fukuro.review/zotero/">Zotero plugin</a> ·
  <a href="https://fukuro.review/guides/">Writing guides</a> ·
  <a href="https://fukuro.review/pricing/">Pricing</a>
</p>

## What is Fukurō AI?

**Fukurō AI** (**Fukurō AI Peer Review**, [fukuro.review](https://fukuro.review/)) is an AI peer review platform and research management workspace for academic authors. Created by [Silvana Trindade](https://fukuro.review/about/), a PhD researcher in Computer Science ([ORCID 0000-0002-5526-6733](https://orcid.org/0000-0002-5526-6733)), it evaluates manuscripts in PDF, DOCX, or TXT before journal submission and tracks versions, ethics approvals, submission files, and reviewer rebuttals through to the journal's decision.

The platform is built for early-career faculty, postdocs, principal investigators, and graduate students who want verifiable, quote-backed diagnostic feedback before facing editorial triage. Fukurō never uses uploaded manuscripts to train AI models, deletes one-off uploads automatically within 3 days, and never rewrites or submits a paper on the author's behalf.

## How automated peer review works in Fukurō

Single-prompt summaries tend to skim long papers, missing cross-section contradictions or citing passages that do not exist. [How automated peer review works in Fukurō](https://fukuro.review/automated-paper-review/) separates evaluation into four sequential stages:

1. **Manuscript parsing and discipline profiling.** Fukurō extracts structured text, section boundaries, tables, and references, then selects one of 10 academic field profiles so a randomized trial, a mathematical proof, and a humanities essay are checked against matching standards.
2. **Parallel specialist evaluation passes.** Focused agents run in parallel across argument-to-evidence alignment, experimental design and reproducibility, EQUATOR Network SAMPL statistical recomputation, cross-section numeric consistency, omitted limitations, and reference verification (up to 60 citations checked against Crossref, OpenAlex, DataCite, Europe PMC, and arXiv for existence and retractions).
3. **Verbatim quotation matching and adversarial verification.** Every candidate finding must quote the exact triggering passage from the manuscript. Programmatic matching confirms the quote exists in the text, and a separate model attempts to refute the finding against its surrounding context; refuted items are discarded before the report is built.
4. **Severity calibration and limitations disclosure.** Surviving findings are deduplicated, rated on a five-level severity scale from minor polish to claim-invalidating defects, and closed with a transparent count of verified findings alongside what automated review could not judge.

## Core pre-submission review and research workspace tools

| Workflow | What Fukurō checks or tracks | Page |
| :--- | :--- | :--- |
| **AI peer review** | Structured, quote-backed critique across contribution, methods, SAMPL statistical reporting, cross-section consistency, citations, and Ask Fukurō follow-up chat. | [AI peer review and paper reviewer](https://fukuro.review/reviewer/) |
| **Pre-submission journal compliance** | Audits CONSORT, ARRIVE, STROBE, and PRISMA reporting items, target journal author instructions, required statements, and extracted figures (axis units, clipped labels, print legibility, caption-to-data alignment). Includes OpenAlex and DOAJ hybrid journal matching on all plans. | [Pre-submission manuscript checker](https://fukuro.review/article-review/) |
| **Academic language editing** | Line-level editing for grammar, clarity, concision, acronym and terminology consistency, and field conventions, sorted into Must fix, Should fix, and Optional polish tiers with one-by-one Accept and Dismiss controls. | [Academic language check](https://fukuro.review/language-check/) |
| **Paper workspace and study management** | One page per manuscript from first draft to final decision: draft-to-draft [manuscript version comparison](https://fukuro.review/manuscript-comparison/), deadlines, a private journal email inbox, editable submission documents, and [study ethics tracking](https://fukuro.review/study-management/) (US IRB, EU/UK REC, Brazil CEP/CONEP, IACUC, CEUA) with shared coauthor workspaces under owner-pays spend caps. | [Paper workspace](https://fukuro.review/paper-workspace/) |
| **Revise-and-resubmit rebuttals** | Pre-check mode decomposes multi-part reviewer comments and surfaces implicit doubts; Post-check mode audits point-by-point response letters against the revised draft so every promised edit is verified in the paper. | [Rebuttal analysis](https://fukuro.review/rebuttal-analysis/) |
| **Reference cleanup and Zotero integration** | Deduplicates up to 1,000 references (including preprints paired with published articles) and groups collections into themes and suggested outlines via BibTeX, RIS, EndNote, PubMed, CSL-JSON, PDF, DOCX, or Zotero 10+. Sends bibliographic metadata only, never PDFs or notes. | [Reference check](https://fukuro.review/reference-check/) · [Fukurō for Zotero](https://fukuro.review/zotero/) |

## Unedited AI peer review sample reports

Rather than publishing synthetic excerpts, Fukurō hosts three open-access (CC BY 4.0) manuscripts run through production on the [unedited sample reviews page](https://fukuro.review/sample-reviews/), each paired with its original PDF, unmodified report PDF, and exact metered credit charge:

| Open-access manuscript | Primary source | Size | Metered charge |
| :--- | :--- | :--- | :--- |
| *Erasing Self-Supervised Learning Backdoor by Cluster Activation Masking* (Qian et al., 2024) | [arXiv:2312.07955](https://arxiv.org/abs/2312.07955) | 12 pages · 9,058 words | 0.2977 credits |
| *Ultrastructural changes in cardiac and skeletal myoblasts following in vitro exposure to monensin, salinomycin, and lasalocid* (Henn et al., 2024) | [DOI 10.1371/journal.pone.0311046](https://doi.org/10.1371/journal.pone.0311046) | 20 pages · 7,197 words | 0.3625 credits |
| *Inflammatory biomarkers and perinatal depression: A systematic review* (Silva-Fernandes et al., 2024) | [DOI 10.1371/journal.pone.0280612](https://doi.org/10.1371/journal.pone.0280612) | 34 pages · 18,886 words | 0.3793 credits |

Short product walkthroughs are available on the [Fukurō demo page](https://fukuro.review/demo/).

## Free browser-based tools for academic papers and systematic reviews

All nine [free academic writing and systematic review tools](https://fukuro.review/tools/) run locally inside the browser using deterministic rules or published statistical formulas. Nothing is uploaded and no AI model is called; every tool works without an account and pairs with an evidence-backed [research writing guide](https://fukuro.review/guides/) citing primary guidelines and literature.

| Stage | Browser tool | Companion reference guide |
| :--- | :--- | :--- |
| **Systematic reviews** ([Systematic review kit](https://fukuro.review/tools/systematic-review-kit/)) | [PICO question and PubMed search builder](https://fukuro.review/tools/pico-search-builder/) | [PICO question to PubMed search guide](https://fukuro.review/guides/pico-question-pubmed-search/) |
| **Systematic reviews** | [PRISMA 2020 and CONSORT 2025 flow diagram generator](https://fukuro.review/tools/prisma-flow-diagram-generator/) | [PRISMA 2020 flow diagram guide](https://fukuro.review/guides/prisma-flow-diagram/) |
| **Systematic reviews** | [Meta-analysis data converter](https://fukuro.review/tools/meta-analysis-converter/) | [Converting SE, CI, and median (IQR) to mean and SD](https://fukuro.review/guides/meta-analysis-data-conversion/) |
| **Systematic reviews** | [GRIM test calculator](https://fukuro.review/tools/grim-test-calculator/) | [How the GRIM test works](https://fukuro.review/guides/grim-test/) |
| **Manuscript writing** | [Free abstract structure checker](https://fukuro.review/tools/abstract-structure-checker/) | [Abstract structure across 10 academic disciplines](https://fukuro.review/guides/abstract-structure/) |
| **Manuscript writing** | [List of abbreviations generator](https://fukuro.review/tools/abbreviation-list-generator/) | [How to make a list of abbreviations](https://fukuro.review/guides/list-of-abbreviations/) |
| **Manuscript writing** | [Journal abbreviation converter (NLM and ISO 4)](https://fukuro.review/tools/journal-abbreviation-converter/) | [Journal abbreviations in references](https://fukuro.review/guides/journal-abbreviations/) |
| **Journal submission** | [Blind review file checker](https://fukuro.review/tools/blind-review-file-checker/) | [How to anonymize a Word or PDF manuscript](https://fukuro.review/guides/anonymize-manuscript/) |
| **Journal submission** | [AI disclosure statement generator](https://fukuro.review/tools/ai-disclosure-generator/) | [AI disclosure statement rules by publisher](https://fukuro.review/guides/ai-disclosure-statement/) |

Related technical articles on the [Fukurō blog](https://fukuro.review/blog/) cover [why manuscripts get desk-rejected and how to prevent it](https://fukuro.review/blog/desk-rejection-why-how-to-avoid/), [statistical reporting mistakes in rejected papers](https://fukuro.review/blog/statistical-mistakes-rejected-papers/), [how to report AI use in a research paper](https://fukuro.review/blog/how-to-report-ai-use-research-paper/), [how to choose a target journal](https://fukuro.review/blog/how-to-choose-journal/), and [finding duplicate references in Zotero](https://fukuro.review/blog/how-to-find-and-remove-duplicate-references-in-zotero/).

## Frequently asked questions

### Does Fukurō AI train models on uploaded manuscripts?

No. Uploaded manuscripts are processed solely to run the checks you request and are never used to train AI models. One-off uploads are deleted automatically within 3 days, papers tracked on Complete stay until you delete them, and forwarded journal emails are deleted 30 days after handling (or 60 days if untouched). See the [Fukurō privacy policy](https://fukuro.review/privacy/).

### Does Fukurō AI write or rewrite uploaded papers?

No. Fukurō is a diagnostic peer review and workflow tool, never a ghostwriter, and it never alters your uploaded file. On Complete, it can draft cover letters, required declarations, and replies to reviewers; every item stays a draft until you review and approve it. Fukurō never submits to a journal or contacts an editor.

### How does Fukurō AI compare with other AI peer review tools?

Fukurō publishes side-by-side feature, privacy, and workflow comparisons against PeerReviewAI, Reviewer3, ScholarsReview, Smart Review, ARBITER, Manusights, PapeReview, PaperReview.ai, and Refine.ink on the [AI peer review tool comparison hub](https://fukuro.review/compare/). The primary structural difference is that Fukurō Complete keeps versions, study ethics approvals, submission documents, journal correspondence, and rebuttal audits linked to the same paper after the initial review.

### How much does Fukurō AI cost?

All nine browser tools require no account, and web reference deduplication (up to 1,000 references), initial theme grouping, and the Zotero plugin are free with any account. **Standard** is $24/month ($240/year) with 25 credits/month covering manuscript AI peer review, reference verification (up to 60 references), language checks, and OpenAlex + DOAJ journal matching. **Complete** is $49/month ($490/year) with 25 credits/month, adding the paper workspace, study management, reporting-guideline and figure audits, rebuttal analysis, and version comparison. Custom **Institution** plans offer shared credit pools ([schedule a demo](https://fukuro.review/schedule-demo/)). Full details live on the [Fukurō pricing page](https://fukuro.review/pricing/).

### Can automated peer review replace human peer reviewers?

No. Automated passes perform best on verifiable, text-grounded defects such as recomputed statistics, omitted reporting-guideline items, retracted citations, and cross-section discrepancies. Judging field-level novelty and experimental design remains human work; Fukurō clears checkable issues early so supervisors, collaborators, and journal reviewers can spend their time on scientific merit.

## Machine-readable resources and official links

- **AI agent and LLM endpoints:** [`llms.txt`](https://fukuro.review/llms.txt) · [`llms-full.txt`](https://fukuro.review/llms-full.txt) · [`pricing.md`](https://fukuro.review/pricing.md) · [`sitemap-index.xml`](https://fukuro.review/sitemap-index.xml)
- **Web application:** [app.fukuro.review](https://app.fukuro.review/register)
- **Languages:** [English (`fukuro.review`)](https://fukuro.review/) · [Español (`fukuro.review/es/`)](https://fukuro.review/es/) · [Português (`fukuro.review/pt/`)](https://fukuro.review/pt/)
- **Audience guides:** [For students](https://fukuro.review/for-students/) · [For researchers](https://fukuro.review/for-researchers/) · [For professors and PIs](https://fukuro.review/for-professors/)
- **Contact:** [support@fukuro.review](mailto:support@fukuro.review) · [Contact page](https://fukuro.review/contact/)
