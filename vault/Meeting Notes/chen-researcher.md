# חן — החוקרת

## Overview

**חן** היא חברת הצוות האחראית על המחקר: איסוף מידע ממקורות חיצוניים, אימות עובדות, סיכום מאמרים, וניתוח מתחרים. ראובן מנתב אליה כל משימה שדורשת מידע שאין ב-context הקיים — והיא משרתת גם את יעל (לפני כתיבה) וגם את יובל (referencing ויזואלי).

נכון לתאריך 2026-05-13, חן עדיין לא מוגדרת כקובץ `agent`. כאשר תוגדר, היא תישב ב-`.claude/agents/chen.md`. היא תזדקק ל-API של מנוע חיפוש — המפתח ב-`.env` (תבנית ב-`.env.example`).

## Files Owned

| קובץ | מה הוא עושה |
|---|---|
| `.claude/agents/chen.md` *(טרם נוצר)* | הגדרת הסוכן של חן — שיטות מחקר, סטנדרטים לאימות מקורות, מבנה דוח מסכם. |

## API Keys שמשמשים אותה

מ-`.env` (ראה [[infrastructure]]):
- `TAVILY_API_KEY` — Tavily Search (ברירת מחדל בתבנית)
- `BRAVE_SEARCH_API_KEY` — Brave Search *(commented out)*
- `SERPER_API_KEY` — Serper / Google search wrapper *(commented out)*

בנוסף, סביר שחן תשתמש ב-`WebFetch` / `WebSearch` הפנימיים של Claude Code.

## Open Questions

- ספק החיפוש המועדף? (Tavily / Brave / Serper / Perplexity?)
- מה רמת הקפדנות הנדרשת? (גוגלינג מהיר vs. fact-checking ברמת עיתון?)
- האם חן מציעה תוצרים גולמיים (רשימת מקורות) או דוח מסוכם?
- באיזה פורמט היא מעבירה ליעל את המחקר? (Markdown bullets / סיכום פרוזה / טבלה?)

## Session Log

### 2026-05-13 — Placeholder לפני יצירת הסוכן [planned]
- **What was done:**
  - נוצר קובץ נושא ב-vault.
  - תועדו ה-API keys הרלוונטיים לחיפוש ומחקר.
- **Decisions:**
  - אין החלטות עדיין — ממתינים לבחירת ספק חיפוש.
- **Notes / Caveats:**
  - אין agent ממשי.
- **Related:** [[project-overview]], [[reuven-ceo]], [[yael-content-writer]], [[infrastructure]], [[skills-inventory]]
