# WASchoolLens

**See every school clearly. Compare what matters.**

WASchoolLens is an independent dashboard for comparing Washington State public schools side by side: test scores, student growth, milestones, discipline, demographics, and a first-of-its-kind **K-12 Pathways** view that maps each child's journey from kindergarten through graduation.

All data comes directly from the [OSPI Washington State Report Card](https://ospi.k12.wa.us/data-reporting/data-portal) (published via [data.wa.gov](https://data.wa.gov)).

> WASchoolLens is not affiliated with OSPI or any school district.

---


> This is a modified fork of [priyde/WASchoolLens](https://github.com/priyde/WASchoolLens) by Priyank A Deshmukh. It adds every school year since 2014-15 and a three-year average.

Site: https://xinaxu.github.io/WASchoolLens/

## Coverage

12 districts: Lake Washington, Bellevue, Northshore, Issaquah, Seattle, Shoreline, Edmonds, Everett, Snohomish, Riverview, Renton and Mercer Island. School years 2014-15 to 2025-26.

The **Data year** menu switches between single years and the three-year average, which is the default.

---

## Dashboard tabs

| Tab | What it shows |
|---|---|
| Test scores | ELA / Math / Science proficiency (SBA & WCAS) |
| Growth (SGP) | Median Student Growth Percentile vs. statewide peers |
| Milestones | KG readiness, attendance, 9th on track, dual credit, 4-year graduation |
| Discipline | Exclusionary suspension / expulsion rates |
| Demographics | Enrollment, FRPL (low income), race/ethnicity, ELL, SpEd, HC |
| Score vs. FRPL | Scatter showing which schools out/under-perform their demographics |
| K-12 Pathways | Every feeder chain (Elem to Middle to High) as one comparable row |

Every metric column has a hover tooltip explaining what it means and citing its exact data source. An "Abbreviation guide" panel (collapsed by default) covers all terms used.

---

## Project structure

```
index.html, contact.html    the site (vanilla JS, no build step)
config.py                   districts, years, data.wa.gov dataset ids, notes per year
fetch_data.py               data.wa.gov API -> raw/ (not committed)
process_data.py             raw/ + the two workbooks -> data/
FeederFlow.xlsx             feeder chains, one sheet per district (none for Renton)
HELP_Assessment_Data.xlsx   OSPI school type codes and data notes
data/index.json             years, districts, notes, what each year is missing
data/<year>/<slug>.json     one district in one school year
data/avg3/<slug>.json       the three-year average
tests/                      checks on the pipeline and the committed data
```

## Run and update

```
python3 -m http.server                 # view at http://localhost:8000
python3 fetch_data.py --force          # download again
uv run process_data.py                 # rebuild data/
python3 -m unittest discover tests
```

When OSPI publishes a new year, add it to `YEARS` in `config.py`. Discipline has one dataset per year, so add its id to `SOURCES`; 2025-26 discipline was not out on 2026-12-29.

`.github/workflows/ci.yml` tests every pull request and deploys `main` to GitHub Pages.

## Data notes & methodology

- **Three-year average**: the plain mean of 2023-24, 2024-25 and 2025-26, each year counting equally. A metric not yet published for the newest year uses the three latest published years (discipline: 2022-23 to 2024-25). Values with fewer years are marked, e.g. "2y". Only schools open in the newest year are listed. For growth it is the mean of yearly medians.
- **Proficiency**: percent of *tested* students at "Consistent Grade Level Knowledge And Above" on the Smarter Balanced Assessment (ELA/Math, grades 3-8 and 10) and WCAS (Science, grades 5/8/11). WA-AIM is excluded. OSPI used to divide by students *expected* to test and [republished](https://data.wa.gov/d/9fjj-2374) its files with the new denominator in 2026, so 2024-25 scores differ from older copies of this site, a lot where many students skipped the test. Scores with under 80% participation are marked ⚠.
- **Older science**: 2014-15 to 2016-17 use MSP/HSPE, or the Biology end-of-course exam for high schools. Not comparable with WCAS.
- **COVID-19**: no state tests in 2019-20; 2020-21 scores come from tests given in fall 2021. No growth data from 2019-20 to 2021-22.
- **SGP**: median Student Growth Percentile, grades 4-8, spring administrations. 1-33 = low growth, 34-66 = typical, 67-99 = high growth.
- **KG Ready%**: WaKIDS, percent of kindergartners ready in all 6 developmental domains. Reporting the language and literacy domains is optional for districts, which can affect this number.
- **Attendance%**: SQSS Regular Attendance, percent of students attending 90%+ of days (fewer than 2 absences per month).
- **Graduation**: Four-Year adjusted cohort rate.
- **Pipeline join key**: all data sources are joined on `SchoolCode` (an OSPI integer identifier), not school name strings, for robustness against naming variations and renames.
- **WaKIDS bridge**: the WaKIDS file lacks `SchoolCode`, so it is joined via a `SchoolOrganizationId` to `SchoolCode` bridge table built from the same year's enrollment file.
- **Privacy suppression**: OSPI redacts small student groups (N<10) and applies top/bottom range capping. Suppressed values appear as dashes, or with ≤ / ≥ when only a bound is published. An average uses the bound as that year's value and keeps the sign.
- **Feeder chains**: sourced from official district feeder pattern documents and boundary maps. Geographic splits, where an elementary school's attendance boundary is divided between two middle or high schools, are shown as separate rows with explanatory notes.

---

## License

All rights reserved. This repository has no open source license, so no permission is granted to copy, modify, or redistribute this code or its content without permission from the author.

Source data is public information published by Washington State OSPI.

(c) 2026 Priyank A Deshmukh.
