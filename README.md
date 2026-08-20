# course-outline-generator

A [Skills](https://skills.sh) skill that analyzes uploaded STEAM / IT course presentation files (PPTX) and generates a structured course document in **Traditional Chinese (繁體中文)** with three parts:

1. **課程簡介 (Course Introduction)** - fills 11 standard fields such as dates, time, venue, target audience, requirements, and splits materials/equipment between the training team and the school.
2. **課程大綱 (Course Outline)** - organizes the slides into chapters (章), lessons (節), teaching content (內容), and materials/equipment (教材及設備), output as a Markdown table.
3. **交付成果 (Deliverables)** - lists project deliverables (教學服務、課程營運、教學簡報、導師教學團隊、器材) in a Markdown table with quantity placeholders, plus a note on teaching-aid (教具) delivery.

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

Fields not found in the uploaded files are left blank (as placeholders) for manual fill-in.

### Part 2 - 課程大綱 (Course Outline)

- Groups lessons into logical chapters (章)
- Maps topics to specific lessons (節)
- Structures teaching content (內容) into three sections - 學習目標 (learning objectives), 課堂內容 (class content, step-by-step bulleted actions), and 學習成果 (learning outcomes) - using dash-style bullet points
- Lists materials & equipment, split between **團隊提供 (team-provided)** and **學校提供 (school-provided)**

Output format: a Markdown table.

### Part 3 - 交付成果 (Deliverables)

Outputs a deliverables table (項目內容 / 數量) covering teaching services (教學服務), course operations (課程營運), teaching slides (教學簡報), teaching team (導師教學團隊), and equipment (器材), followed by a note about teaching-aid (教具) delivery.

The table follows this standard framework but is **flexible**: rows may be added or removed to match the actual course slides/materials provided (e.g., extra equipment, teaching aids, or material packs). Quantities are filled in when derivable from the slides, otherwise left as placeholders for manual entry.

| 項目內容 | 數量 |
| :--- | :--- |
| 教學服務 | |
| 課程營運 | （留空） |
| • 教學簡報 | （留空） |
| • 導師教學團隊 | （留空） |
| • 器材 | （留空） |

備註：教具與材料將會在課程前運送到學校進行預備及儲存。學校需要協助進行教具材料管理。

## Usage

Upload your course PPTX file(s) and ask, for example:

> 幫我分析課程簡報，生成課程簡介和課程大綱

## Files

- `SKILL.md` - the skill definition.

## License

MIT