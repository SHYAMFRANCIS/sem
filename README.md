# sem

![Content](https://img.shields.io/badge/content-study--notes-blue)
![Format](https://img.shields.io/badge/format-Markdown%20%7C%20PDF-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

Semester exam study material: complete revision notes for **CS3591 Computer Networks** (Units I–II) and **CCW331 Business Analytics**, with question banks, diagrams, comparison tables, formulas, and last-minute revision sheets.

## Features

- **CS3591 Computer Networks** (`CS3591-Computer-Networks/`) — full Units I (Intro + Application Layer) & II (Transport Layer) study system built from the Dept. of AI & DS course PDFs (v2, 2023–2024):
  - Main study file with 30 topics, diagrams, tables, callouts
  - Ranked 15-mark question bank with exam-ready answers
  - All 45 required diagrams in one file, 12+ comparison tables
  - 2-mark rapid revision, last-minute checklist, formulas / port numbers / header sizes + exam traps
- **Business Analytics** (`ba/`) — CCW331 semester master study material plus all workflow diagrams (Markdown + `.docx`), Unit I/II PDFs, and `ba3/` semester-exam master material with Unit III/IV PDFs.

## Tech Stack

- Content only: Markdown notes + PDFs + one `.docx`. No code, no dependencies, no build.
- Notes use Obsidian-style `[[wikilinks]]`, callouts (`> [!abstract]`), and front-matter tags — best viewed in [Obsidian](https://obsidian.md/) or any Markdown reader.

## Structure

```text
sem/
├── CS3591-Computer-Networks/
│   ├── 00_Index.md                          # index + study map (start here)
│   ├── CS3591_Units_1_and_2_Study_Material.md  # ⭐ main file: all 30 topics
│   ├── 01_15_Mark_Question_Bank.md
│   ├── 02_Master_Diagrams.md
│   ├── 03_Comparison_Tables.md
│   ├── 05_2_Mark_Questions.md
│   ├── 06_Last_Minute_Revision.md
│   └── 07_Formulas_and_Port_Numbers.md
└── ba/
    ├── BUSINESS_ANALYTICS_SEMESTER_MASTER_NOTES.md
    ├── Business_Analytics_All_Workflow_Diagrams.md
    ├── Business_Analytics_All_Workflow_Diagrams.docx
    ├── UNIT I NOTES.pdf
    ├── UNIT II NOTES.pdf
    └── ba3/
        ├── Business_Analytics_Semester_Exam_Master_Study_Material.md
        ├── UNIT III  NOTES .pdf
        └── UNIT IV NOTES.pdf
```

> Scope note (per `00_Index.md`): the CS3591 material covers Units I–II only — nothing from Units III–V.

## Installation

None — clone (or download) and read:

```bash
git clone https://github.com/SHYAMFRANCIS/sem.git
cd sem
```

For the linked navigation (`[[...]]` links, callouts) to work, open the folder as an Obsidian vault.

## Usage

1. **Computer Networks:** open `CS3591-Computer-Networks/00_Index.md` and follow the study map → main material → question bank → diagrams → revision sheets.
2. **Business Analytics:** open `ba/BUSINESS_ANALYTICS_SEMESTER_MASTER_NOTES.md` (or the `ba3/` exam master for Units III–IV).
3. PDFs (`UNIT I NOTES.pdf`, …) are the source course notes the Markdown was distilled from.

## Examples

Suggested revision flows:

- **Deep study:** `CS3591_Units_1_and_2_Study_Material.md` → `01_15_Mark_Question_Bank.md` → `02_Master_Diagrams.md`
- **Night before:** `06_Last_Minute_Revision.md` → `07_Formulas_and_Port_Numbers.md` → `05_2_Mark_Questions.md`
- **Compare-and-contrast answers:** `03_Comparison_Tables.md` (12+ tables, e.g. OSI vs TCP/IP, TCP vs UDP)

## Configuration

None — static notes, no config.

## Contributing

1. Fork and branch.
2. Keep the one-file-per-purpose layout; update `00_Index.md` if you add a file.
3. Exam answers should stay source-grounded in the course PDFs.
4. Open a pull request.

## License

MIT — no license file is currently present; MIT applies by default for reuse of these notes. (Source course PDFs remain the property of their authors.)
