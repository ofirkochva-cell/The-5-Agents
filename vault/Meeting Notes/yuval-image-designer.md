# יובל — מעצב התמונות

## Overview

**יובל** הוא חבר הצוות האחראי על כל היצירה הוויזואלית: יצירת תמונות, אילוסטרציות, באנרים, ועיצובים גרפיים. ראובן מנתב אליו משימות שדורשות תוצר ויזואלי.

נכון לתאריך 2026-05-13, יובל עדיין לא מוגדר כקובץ `agent`. כאשר ייווצר, הוא יישב ב-`.claude/agents/yuval.md`. הוא ייעזר ב-API חיצוני ליצירת תמונות — המפתח נשמר ב-`.env` (תבנית ב-`.env.example`).

## Files Owned

| קובץ | מה הוא עושה |
|---|---|
| `.claude/agents/yuval.md` *(טרם נוצר)* | הגדרת הסוכן של יובל — סגנון, ספק תמונות מועדף, prompts בסיסיים. |

## API Keys שמשמשים אותו

מ-`.env` (ראה [[infrastructure]]):
- `OPENAI_API_KEY` — אם נשתמש ב-DALL·E / gpt-image דרך OpenAI
- `REPLICATE_API_TOKEN` — אם נשתמש ב-Replicate (Flux / SDXL וכו') *(commented out כברירת מחדל)*
- `STABILITY_API_KEY` — אם נשתמש ב-Stability AI *(commented out)*

## Open Questions

- איזה ספק תמונות הוא הברירת מחדל? (OpenAI / Replicate / Stability)
- מה הסגנון הוויזואלי שיובל מחויב אליו? (פוטוריאליסטי / איור / פלאט / מותגי?)
- האם יש פלטת צבעים / לוגו / brand guidelines קיימים?
- מה תהליך העבודה — האם יעל מספקת לו brief טקסטואלי, או שהוא מקבל prompt גולמי מראובן?

## Session Log

### 2026-05-13 — Placeholder לפני יצירת הסוכן [planned]
- **What was done:**
  - נוצר קובץ נושא ב-vault.
  - תועדו ה-API keys הרלוונטיים מ-`.env.example`.
  - תועדו השאלות הפתוחות לגבי הסגנון והספק.
- **Decisions:**
  - אין החלטות עדיין — ממתינים לבחירת ספק תמונות.
- **Notes / Caveats:**
  - אין agent ממשי. תכל'ס יובל עוד "לא בא לעבודה".
- **Related:** [[project-overview]], [[reuven-ceo]], [[yael-content-writer]], [[infrastructure]], [[skills-inventory]]
