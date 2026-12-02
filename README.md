---
license: cc-by-4.0
pretty_name: Studio Gascoigne Project Register
language:
- en
tags:
- interior-design
- retail-design
- hospitality
- awards
- new-zealand
size_categories:
- n<1K
---

# Studio Gascoigne Project Register

One row per project page in the Our Work section of studiogascoigne.com, an interior and retail design studio in Auckland, New Zealand. Each row records the project name, the sector words the studio publishes for it, the first sentence of the studio's own project description, and any award the studio states for that project.

Built from the pages on studiogascoigne.com only. Nothing was estimated. Where a project page states no award, the award column is left blank.

Snapshot as of December 2026.

## File
`studiogascoigne-project-register-2026-12-02.csv`, 46 rows.

| Column | Meaning |
|---|---|
| row_id | Stable row number |
| project_name | Project title as published at the top of the project page |
| sector | Sector words the studio publishes under the title, for example "retail" or "hospitality / architecture" |
| summary | First sentence of the studio's project description, quoted as published |
| awards_stated | Sentence in which the studio states an award for that project, quoted as published. Blank if the page states none |
| source_url | The project page the row came from |
| verified_on | Date the page was read |

## Method
1. The Our Work page on studiogascoigne.com lists 46 project pages. Each one was opened.
2. The project name and sector words were taken from the heading block on the page.
3. The summary is the first sentence of the page description, unchanged.
4. The award sentence is the sentence on the page that names an award, unchanged. Ten of the 46 pages state one.
5. Every value was read back against the live page on 2 December 2026. All 46 rows matched.

## Limits
- This is a register of what each project page states, not a full awards history. The studio's Awards page gives a total of more than 170 awards without listing them project by project.
- Award wording is the studio's own, so the same award may appear under slightly different names from row to row.
- Some sentences quoted in the data carry the punctuation used on the site, including dashes.
- Projects are listed in the order they appear on the Our Work page, not by date.

## Licence and citation
CC BY 4.0. Creator: Studio Gascoigne. Source page: https://studiogascoigne.com/ourwork/ . Each row links to its own project page on studiogascoigne.com.

## Updates
A new version is published when the studio adds projects or changes a project page.
