# BMS Weekly Report Generator
A skill for generating weekly BMS (Battery Management System) technology tracking reports and pushing them to WeChat Official Account draft box.
## Features
- 6 sections: Trends, Papers, Vendor News, Open Source, Patents, Standards
- 6+4 paper composition: 6 high-IF journal papers + 4 arXiv preprints
- Source rating per **Admiralty / NATO AJP-2.1**: dual-character rating (Source Reliability A–F × Information Credibility 1–6, e.g. `B2`) with color-coded badges
- WeChat Official Account draft box integration
- Idempotent draft push (`draft/update`, no duplicate drafts)
- Post-push verification with read-back checking
- Cross-issue deduplication against the previous three issues
- Cover image generation with PIL (deterministic, no AI)
- Chinese expression audit gate before every push (`chinese-pos-expression-audit`)
## Report Structure
1. **本周趋势展望** (3-5 trend items)
2. **一、学术论文进展** (10 papers: 6 journal + 4 arXiv)
3. **二、厂商动态** (10 vendor news items)
4. **三、开源项目与数据集** (10 GitHub projects)
5. **四、专利技术** (10 patents)
6. **五、行业标准** (10 standards)
A source-grading legend block (Admiralty AJP-2.1) is inserted between the trends section and Section 一.
## Usage
Invoke when user asks to generate/publish/update the BMS weekly report or says "BMS 算法追踪".
## Documentation
- `SKILL.md` — skill definition (rating rules, HTML templates, pitfalls, checklist)
- `docs/SPEC.zh-CN.md` — full Chinese requirements spec & implementation guide (v2.0, migrated from the former `bms-weekly-report-skill` repo)
## Latest Updates
**2026-12-13**
- **Expression audit gate (MANDATORY)**: after the HTML is generated and format/link/dedup checks pass, the whole article must pass a part-of-speech level review with `chinese-pos-expression-audit`. Fixes are written back into the generator script, the HTML is rebuilt and the checks re-run; nothing is pushed until the audit passes.
- The audit skill is **not bundled** in this repo — see Dependencies.
**2026-10-22**
- **Alignment fix (CRITICAL)**: WeChat justifies divs by default, stretching long English paper titles (`9 · System Identification…`) into a huge gap after `9 ·`. All entry sections and text divs now carry `text-align:left`, with a read-back check.
- **Cross-issue deduplication**: new mandatory step comparing the draft with the previous 3 issues (identity keys: DOI / arXiv ID / GitHub release tag / standard `hcno`). Rules: 0 exact duplicates; ≤1 release per GitHub repo per issue; no standard number repeated within 4 issues. Fixed 3 repeated standards (GB/T 48072, GB/T 47136, GB 48146) and 4 Predbat entries in one issue.
- **Idempotent push**: `draft_id.txt` + `draft/update` so revisions never create duplicate drafts.
- **Data collection recipes**: verified endpoints for Crossref, arXiv API, Sina search API, openstd, GitHub releases search.
- New pitfalls 27–31 (justify gaps, repeated standards, transient GitHub timeouts, qixin 403, single-repo over-representation).
**2026-08-18**
- Cover finalized: PIL-rendered hierarchical layout (title 160pt / date 111pt, ~1.8:1) replacing all equal-height attempts; AI generation banned for covers
- SPEC.zh-CN.md cover section rewritten to match; 2026-08-17 Admiralty implementation scripts added as examples
**2026-08-17**
- Adopted Admiralty/NATO AJP-2.1 dual-character source rating (A–F × 1–6), replacing legacy T1-T4 tiers
- Full rating audit: 吉利 entry re-sourced to 财联社/新浪财经 editorial (B2), CATL patent link switched to Google Patents first-hand, 海辰 patent relay downgraded to C3
- Merged the former private `bms-weekly-report-skill` repo into this repo (spec doc migrated to `docs/SPEC.zh-CN.md` with Admiralty grading)
- New pitfalls: CEC consultation-notice grading (B2 not A2), cj.sina.com.cn is self-media, aggregator search-page links forbidden
**2026-08-02**
- Added pitfalls 17-23 based on production experience (OFweek 403, IEEE DOI format, Elsevier DOI year mismatch, Google Patents timeout, MIIT 403, cover layout, Unicode scan refinement)
## Dependencies
- **`chinese-pos-expression-audit`** — required by the expression audit gate. Install it separately under the agent's skills directory (e.g. `~/.trae-cn/skills/chinese-pos-expression-audit/`).
  - Upstream: [`ditingdapeng/ThinkingLearning`](https://github.com/ditingdapeng/ThinkingLearning) → `chinese-pos-expression-audit/`.
  - License: its README states 「个人学习使用」 and the repo ships no LICENSE file; its `references/` are organized from 李笑来写作课六讲的转写稿（transcripts of a paid writing course).
  - Therefore this repo does **not** redistribute that skill. Do not copy it here. If it is missing locally, install it first; the gate must not be skipped and the draft must not be pushed.
## License
MIT
