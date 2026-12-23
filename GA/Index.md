# GA Question Index: topic-wise previous-year questions (2026, 2025, 2022)

> One master index of every **General Awareness** question found in the RRB Group D papers in `PYQ2026`, `PYQ2025` and `PYQ2022`, grouped by topic. Each topic has its own sheet with the full questions, options and the correct answer.

## Contents

1. [Question counts by topic and year](#1-question-counts-by-topic-and-year)
2. [Papers covered](#2-papers-covered)
3. [How this was built and its limits](#3-how-this-was-built-and-its-limits)

---

## 1. Question counts by topic and year

Average per paper = questions / papers (2026: 45 papers, 2025: 57 papers, 2022: 90 papers). The 2022 columns are approximate (see section 3).

| # | Topic | Sheet | 2026 | 2025 | 2022 (approx.) | **Total** | Avg / paper 2026 | Avg / paper 2025 | Avg / paper 2022 |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | Sports | [01-sports.md](topics/01-sports.md) | 147 | 199 | 186 | **532** | 3.27 | 3.49 | 2.07 |
| 2 | Awards, Books, Persons and Appointments | [02-awards-persons.md](topics/02-awards-persons.md) | 105 | 110 | 106 | **321** | 2.33 | 1.93 | 1.18 |
| 3 | Government Schemes, Policies, Acts and Budget | [03-schemes-policies.md](topics/03-schemes-policies.md) | 91 | 116 | 182 | **389** | 2.02 | 2.04 | 2.02 |
| 4 | Economy, Banking, Indexes and Reports | [04-economy-indexes.md](topics/04-economy-indexes.md) | 114 | 189 | 241 | **544** | 2.53 | 3.32 | 2.68 |
| 5 | Defence, Science, Technology and Space | [05-defence-science.md](topics/05-defence-science.md) | 157 | 143 | 114 | **414** | 3.49 | 2.51 | 1.27 |
| 6 | Polity and Constitution | [06-polity.md](topics/06-polity.md) | 82 | 77 | 325 | **484** | 1.82 | 1.35 | 3.61 |
| 7 | International Affairs and Agreements | [07-international.md](topics/07-international.md) | 47 | 58 | 52 | **157** | 1.04 | 1.02 | 0.58 |
| 8 | States, Environment, Geography, Days and Events | [08-states-environment-days.md](topics/08-states-environment-days.md) | 85 | 140 | 205 | **430** | 1.89 | 2.46 | 2.28 |
| 9 | History, Culture and Society | [09-history-culture.md](topics/09-history-culture.md) | 12 | 9 | 157 | **178** | 0.27 | 0.16 | 1.74 |
| 10 | Miscellaneous | [10-miscellaneous.md](topics/10-miscellaneous.md) | 60 | 99 | 232 | **391** | 1.33 | 1.74 | 2.58 |
| | **Total** | | 900 | 1140 | 1800 | **3840** | 20.00 | 20.00 | 20.00 |

## 2. Papers covered

| Year | Papers | Source | Text |
|---|---:|---|---|
| 2026 | 45 | `PYQ2026/` (Aug 2026, Hindi, 3 exact duplicate files ignored) | real text, green tick |
| 2025 | 57 | `PYQ2025/` (27 Nov 2025 to 10 Feb 2026, Hindi) | real text, green tick |
| 2022 | 90 | `PYQ2022/` (scanned images) | OCR + picture |

## 3. How this was built and its limits

- **2025 and 2026:** every paper has four sections in a fixed order, and General Awareness is **Q.81 to Q.100** (20 questions). They were read from the PDF text; the correct option is the one printed in green with a tick. All questions have exactly one detected answer and four options. No GA question in these papers used a figure.
- **2022:** the PDFs are images and are **not split into sections**. Each question was read with Hindi OCR, and a text classifier trained on the 2025 and 2026 papers picked the **20 most GA-like questions per paper** (the official count is 20). On a check against the 60 hand-labelled GA questions of the 2022 analysis, about 85% were found, so some non-GA questions will be included and some static GK questions missed. Each 2022 entry shows the original picture, which is the reliable version, and the answer comes from the tick icon in the picture.
- **Topics** were assigned by keyword rules on the question text. On the 118 labelled GA questions of the 2025 and 2026 analyses the sheet agreed with the analysis label about 59% of the time; much of this is overlap between topics (for example a sports award can be Sports or Awards), so use the sheets by topic but also scan neighbours.
- **Current affairs date quickly.** An answer is right *as of the paper*; check anything with a rank, a holder or a date again.
- The same question often repeats across shifts; each paper is listed separately.
