# יובל — מעצב התמונות

## Overview

**יובל** הוא חבר הצוות האחראי על כל היצירה הוויזואלית: יצירת תמונות, אילוסטרציות, באנרים, ועיצובים גרפיים. ראובן מנתב אליו משימות שדורשות תוצר ויזואלי.

נכון לתאריך 2026-05-13, יובל **מוגדר כ-sub-agent בפועל** ב-`.claude/agents/yuval.md`. הוא משתמש בסקיל `gpt-image-gen` שקורא ל-OpenAI Images API (מודל `gpt-image-2`). תהליך העבודה שלו (7 שלבים): סריקת `yuval/reference/` → חילוץ מאפיינים ויזואליים → ניסוח prompt באנגלית → קריאה לסקיל → שמירה ב-`yuval/outputs/<date>-<slug>.png` + sidecar `.txt` עם ה-prompt → verification → דיווח לראובן.

הסוכן מצומצם בכלים (`Read, Write, Bash, Glob`). Bash דרוש לקריאה ל-API. עקביות ויזואלית מובטחת דרך references — תמונות שיופיעו ב-`yuval/reference/` יהוו את "ה-DNA הסגנוני" של הצוות.

## Files Owned

| קובץ | מה הוא עושה |
|---|---|
| `.claude/agents/yuval.md` | הגדרת ה-sub-agent של יובל — frontmatter, triggers (HE+EN), tools, ו-system prompt בעברית עם flow של 7 שלבים. |
| `.claude/skills/gpt-image-gen/SKILL.md` | מעטפת דקה ל-OpenAI Images API. מקבל prompt + output-path, מחזיר PNG. |
| `yuval/reference/` | תמונות השראה ואופציונלית `style-notes.md`. ריקה כרגע (`.gitkeep` בלבד) — המשתמש יוסיף לפי הצורך. |
| `yuval/outputs/` | תמונות גולמיות שיובל יצר + sidecar `.txt` עם ה-prompt לאיטרציה. ריקה כרגע. |

## API Keys שמשמשים אותו

מ-`.env` (ראה [[infrastructure]]):
- `OPENAI_API_KEY` — **בשימוש פעיל** דרך `gpt-image-gen`.
- `REPLICATE_API_TOKEN` — *לא בשימוש* (commented out ב-`.env.example`).
- `STABILITY_API_KEY` — *לא בשימוש* (commented out).

## Open Questions

- האם להוסיף `yuval/reference/style-notes.md` עם תיאור טקסטואלי של הסגנון, או להסתפק בתמונות reference בלבד? תלוי במה שהמשתמש יבחר לטעון.
- מתי לעבור ל-`quality: high` (כרגע `medium`)? כששמרנו על תקציב נמוך עדיף `medium`; ל-hero shots ייתכן ש-`high` יצדיק את עצמו.
- האם להוסיף תמיכה ב-sizes נוספים (1024x1536 portrait, 1536x1024 landscape) לתמונות hero/social? כרגע כל התמונות 1024x1024.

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

### 2026-05-13 — יצירת sub-agent יובל + skill gpt-image-gen [shipped]
- **What was done:**
  - נוצר `.claude/skills/gpt-image-gen/SKILL.md` — מעטפת ל-OpenAI Images API עם `gpt-image-2`. כוללת Bash flow (jq), Python fallback, verification, error handling, ואזהרה מפורשת לא לשנות את שם המודל.
  - נוצר `.claude/agents/yuval.md` — sub-agent בעברית עם flow של 7 שלבים (סריקת reference → חילוץ מאפיינים → בחירת רכיבים → ניסוח prompt → קריאה לסקיל → sidecar TXT → verification + דיווח).
  - נוצרו `yuval/reference/.gitkeep` ו-`yuval/outputs/.gitkeep`.
  - עודכן `CLAUDE.md`: triggers ליובל (HE+EN), קטע חדש "תהליך משולב יעל + יובל" (placeholders → חילוץ → יובל פר תמונה → integration ל-`Output/images/`), וקטע "מבנה התיקיות" מורחב.
  - עודכן `.claude/agents/yael.md`: יעל מסמנת `{{IMAGE_NEEDED: "..."}}` בכתיבה, מדווחת רשימה לראובן, וגבול חדש שאסור לה לייצר תמונות בעצמה.
- **Decisions:**
  - **ספק התמונות:** OpenAI דרך `gpt-image-2`. הוחלט להתעלם מ-Replicate/Stability בשלב זה — `OPENAI_API_KEY` הוא המפתח היחיד הפעיל.
  - **שם המודל:** `gpt-image-2` (יצא 21 באפריל 2026). המשתמש הדגיש שלא להציע אלטרנטיבות (`dall-e-3`/`gpt-image-1`); זה מתועד גם בסקיל וגם בסוכן.
  - **API parameters קבועים:** `size: 1024x1024`, `quality: medium`, `output_format: png`. ניתן להעלות בהמשך לפי הצורך.
  - **placement של תמונות בפלט הסופי:** העתקה ל-`Output/images/<base>-<N>.png` (ולא reference ל-`yuval/outputs/`). שומר על העיקרון של יעל ש-HTML הוא standalone לפתיחה בדאבל-קליק.
  - **slug rules:** `<YYYY-MM-DD>-<2-4-word-ascii-slug>.png` ב-`yuval/outputs/`. sidecar `.txt` עם ה-prompt לאיטרציה.
  - **כלים:** `Read, Write, Bash, Glob`. Bash נדרש לקריאה ל-API; Edit לא נדרש (יובל לא מערוך קבצים קיימים).
  - **Default style** כשאין reference: "modern, clean editorial illustration, muted palette, ample whitespace". נכנס לסוכן כברירת מחדל.
- **Notes / Caveats:**
  - `yuval/reference/` ריקה כרגע — יובל פועל ב-default style עד שהמשתמש יוסיף תמונות השראה.
  - הסשן הבא של Claude Code אמור לטעון את `yuval.md` כסוכן רשום. אז ההפעלה הראשונה בפועל תהיה `Agent(subagent_type: yuval, ...)`.
  - ה-API key ב-`.env` עדיין ריק — צריך למלא ידנית לפני הקריאה הראשונה.
- **Related:** [[project-overview]], [[reuven-ceo]], [[yael-content-writer]], [[infrastructure]], [[skills-inventory]]
