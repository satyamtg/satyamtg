# Changelog

All notable changes to the résumé repository are documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [2026.12.19] — 2026-12-19

### Changed
- SDE III: the catalog system now has its own bullet as PULSE, second in the list: live multi-agent catalog creation and audit with human approval, showcased at Tata InnoVista 2026
- CV: two PULSE bullets replace the previous catalog bullet
- 1-page résumé: removed the catalog clause from the 1mg MCP bullet and shortened "core orchestration layer" to "core layer", so it stays at one page

---

## [2026.12.17] — 2026-12-17

### Fixed
- Education: CGPA corrected from 9.26 to 9.17 (all 4 variants); PDFs rebuilt. No other text changed.

### Removed
- `resumes/general/satyamtg_resume_general.pdf`: the stale single-file résumé from before the variant structure (it still listed SDE II as current and the old claims). It remains in git history.

---

## [2026.12.12] — 2026-12-12

### Fixed
- Education: "Expected June 2021" → "June 2021" (all 4 variants)
- CV, SDE II: removed "cutting third-party integration time by 30x" from the Care Plan & Loyalty bullet; the 30x applies only to the SDE I partner-onboarding system
- SDE III: replaced the rounded "30%+ throughput" with the measured figures from the paper (31.8% shorter PR review cycles, 28% more code shipped; arXiv:2509.19708)
- Open Source (GSoC): "~10x" printed as a blank gap (a bare `~` is a non-breaking space in LaTeX); now renders as ∼10x

### Added
- SDE II: restored the multi-model backend bullet (typed, stateless, region-aware rate limiting, prompt caching; latency and errors cut by 60%+) that was dropped in the 2026.07.19 rewrite

### Changed
- 1-page résumé: the SDE III adoption bullet and the restored SDE II backend bullet use shorter wording so the page stays at one page; the CV keeps the full wording
- Rebuilt all 4 PDFs with TeX Live 2026; the original sources, rebuilt with the same toolchain, produced text identical to the previous PDFs

---

## [2026.07.19] — 2026-07-19

### Added
- Nested variant structure under `resumes/`:
  ```
  resumes/
  ├── resume/          1-page résumé
  │   ├── classic/     Default font — ATS optimised  (resume.tex + resume.pdf)
  │   └── modern/      Roboto — human-friendly       (resume.tex + resume.pdf)
  └── cv/              2-page curriculum vitae
      ├── classic/     Default font — ATS optimised  (cv.tex + cv.pdf)
      └── modern/      Roboto — human-friendly       (cv.tex + cv.pdf)
  ```
- LaTeX source (`.tex`) for all 4 variants stored alongside their compiled PDF
- Compiled PDFs for all 4 variants (latest as of 2026-07-19)

### Notes
- Release assets on GitHub should be named: `resume-modern.pdf`, `resume-classic.pdf`,
  `cv-modern.pdf`, `cv-classic.pdf` to match the `/releases/latest/download/` URLs
  referenced by the portfolio site.

---

## [2025.x] — legacy (prior to 2026.07.19)

- `resumes/general/satyamtg_resume_general.pdf` — single flat PDF (superseded by above structure; removed in 2026.12.17)