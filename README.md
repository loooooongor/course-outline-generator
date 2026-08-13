# course-outline-generator

A [Skills](https://skills.sh) skill that analyzes uploaded STEAM / IT course presentation files (PPTX) and generates a structured course document in **Traditional Chinese (繁體中文)** with two parts:

1. **課程簡介 (Course Introduction)** - fills 11 standard fields such as dates, time, venue, target audience, requirements, and splits materials/equipment between the training team and the school.
2. **課程大綱 (Course Outline)** - organizes the slides into chapters (章), lessons (節), teaching content (內容), and materials/equipment (教材及設備), output as a Markdown table and a plain-text list.

[![skills.sh](https://skills.sh/b/loooooongor/course-outline-generator)](https://skills.sh/loooooongor/course-outline-generator)

## Install

```bash
npx skills add loooooongor/course-outline-generator
```

## What it does

### Part 1 - 課程簡介 (Course Introduction)

Fills the following fields from the uploaded slides:

| Field | 欄位 |
| --- | --- |
| Document modified date | 文件修改日期 |
| Activity date | 活動日期 |
| Time | 時間 |
| Venue | 地點 |
| Target audience | 對象 |
| Course introduction | 課程簡介 |
| Format | 形式 |
| Course requirements | 課程要求 |
| Equipment & materials (purchased by TURNED-E!) | 器材物資（TURNED-E!採購項目） |
| Course materials (prepared by TURNED-E!) | 課程材料（由TURNED-E!預備） |
| Course materials (prepared by the school) | 課程材料（由校方於課前預備） |

If any field cannot be found in the uploaded files, the agent **asks the user** for it instead of guessing.

### Part 2 - 課程大綱 (Course Outline)

- Groups lessons into logical chapters (章)
- Maps topics to specific lessons (節)
- Summarizes teaching content in 80-150 characters (內容)
- Lists materials & equipment, split between **團隊提供 (team-provided)** and **學校提供 (school-provided)**

Output formats: a Markdown table and a plain-text list (for Word/Excel).

## Usage

Upload your course PPTX file(s) and ask, for example:

> 幫我分析課程簡報，生成課程簡介和課程大綱

## Files

- `SKILL.md` - the skill definition.

## License

MIT