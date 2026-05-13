# חן — החוקרת

## Overview

**חן** היא חברת הצוות האחראית על מחקר ברשת: היא מקבלת מראובן נושא, מחפשת מקור איכותי חי באמצעות `WebSearch` ו-`WebFetch` הפנימיים של Claude Code, ושומרת את הקובץ ב-`Content/` עם frontmatter מלא (`source_url`, `source_title`, `fetched_at`). היא לא מסכמת ולא משכתבת — היא רק מספקת חומר גלם איכותי שיעל תשכתב לסגנון הצוות.

נכון לתאריך 2026-05-13, חן **מוגדרת כ-sub-agent בפועל** ב-`.claude/agents/chen.md`. הסוכן מצומצם בכלים (`WebSearch, WebFetch, Read, Write, Edit, Glob, Grep`) — אין לה Bash ואין לה API חיצוניים פרט ל-WebSearch/WebFetch הפנימיים.

**ההבדל בין חן ל-LLM רגיל:** מידע עכשווי (חיפוש חי, לא ידע ישן); מקורות אמיתיים עם לינקים שאפשר לפתוח ולאמת; פחות הזיות (חן מעבירה את המקור כמו שהוא, פלוס frontmatter).

**זיכרון חיפושים:** חן מנהלת לוג ב-`chen/Memory/searches.md`. לפני כל חיפוש היא `Grep` על מילות המפתח ובודקת אם חיפשה משהו דומה ב-30 הימים האחרונים. לנושאים דינמיים (חדשות, מחירים, סטטיסטיקות) — תמיד מחפשת מחדש.

## Files Owned

| קובץ | מה הוא עושה |
|---|---|
| `.claude/agents/chen.md` | הגדרת ה-sub-agent של חן — frontmatter עם triggers (HE+EN), tools, ו-system prompt בעברית עם flow של 7 שלבים. |
| `chen/Memory/searches.md` | לוג חיפושים. כל entry: timestamp, מילות מפתח, שאילתות, מקורות שנמצאו (עם דירוג כוכבים), המקור הנבחר, ושם הקובץ שנשמר ב-`Content/`. |
| `Content/<YYYY-MM-DD>-<slug>.md` *(נכתב על ידי חן בכל ריצה)* | קובץ המקור עם frontmatter (`source_url`, `source_title`, `source_author`, `source_date`, `fetched_at`, `fetched_by: chen`, `language`) + תוכן המקור נקי מ-ads/CTAs. |

## API Keys שמשמשים אותה

**לא משתמשים ב-API חיצוניים.** WebSearch/WebFetch הפנימיים של Claude Code מספיקים. ה-keys שב-`.env.example` (`TAVILY_API_KEY`, `BRAVE_SEARCH_API_KEY`, `SERPER_API_KEY`) **לא בשימוש כרגע** — נשארים כאופציה עתידית אם נצטרך יותר שליטה.

## Open Questions

- האם להוסיף שלב fact-checking נפרד (שחן מאמתת ציטוטים/נתונים מול מקור שני)? כרגע היא רק מעבירה מקור יחיד.
- מה קורה כשחן לא מוצאת מקור איכותי כלל? כרגע היא תדווח לראובן ש"לא נמצא מקור איכותי" — האם להוסיף fallback למקור בינוני עם אזהרה?
- האם להאריך/לקצר את חלון ה-30 ימים בזיכרון? תלוי בקצב שינוי הנושאים בפועל.
- מתי להעביר ל-Tavily/Brave APIs (אם בכלל)? סביר רק אם נראה ש-`WebSearch` הפנימי לא מספיק עמוק לחלק מהנושאים.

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

### 2026-05-13 — יצירת sub-agent חן + memory protocol + full orchestration [shipped]
- **What was done:**
  - נוצר `.claude/agents/chen.md` — sub-agent בעברית עם flow של 7 שלבים (קליטה → בדיקת זיכרון → WebSearch → סינון איכות → WebFetch + שמירה ב-Content/ → תיעוד ב-Memory → דיווח לראובן).
  - נוצר `chen/Memory/searches.md` — קובץ ראשוני עם header, פורמט entry קבוע, והנחיות שימוש לחן.
  - עודכן `CLAUDE.md`: triggers לחן (HE+EN), קטע מאוחד "תהליכי עבודה" שכולל את שני המסלולים (חן→יעל→יובל מלא, ויעל+יובל בלבד למקורות קיימים), טבלת דוגמאות לניתוב, ושורת `chen/Memory/searches.md` במבנה התיקיות.
- **Decisions:**
  - **ספק חיפוש: built-in.** משתמשים ב-`WebSearch`/`WebFetch` הפנימיים של Claude Code, ולא ב-Tavily/Brave/Serper APIs. סיבה: לא דורש מפתח נוסף, איכות סבירה ל-MVP, ופחות תלויות חיצוניות.
  - **חלון זיכרון: 30 יום** + חריגה לנושאים דינמיים (חדשות/מחירים/סטטיסטיקות תמיד dimsearch מחדש).
  - **Grep על Memory** הוא הסקרינג הראשוני — דורש שחן תקפיד על פורמט entry קבוע (timestamp בכותרת `##`, מילות מפתח בשורה נפרדת).
  - **חן לא מסכמת ולא משכתבת.** היא מעבירה את המקור כמו שהוא + frontmatter. הסיכום והשכתוב הם של יעל. זה שומר על הפרדת תפקידים נקייה ומאפשר fact-check ידני מול ה-frontmatter.
  - **frontmatter קבוע** (`source_url`, `source_title`, `source_author`, `source_date`, `fetched_at`, `fetched_by`, `language`) — נדרש כדי שיעל וראובן יוכלו לאמת את המקור גם אחרי שכתוב.
  - **חן לא קוראת ליעל ישירות.** היא מדווחת לראובן והוא מחליט אם להמשיך לתהליך השכתוב. שומר על שליטת ה-CEO בזרימה.
- **Notes / Caveats:**
  - חן עוד לא הופעלה בפועל. ההפעלה הראשונה תהיה מבחן אמת לאיכות ה-`WebSearch` הפנימי. אם נראה שהיא נדבקת ב-aggregators או SEO-content — נשקול Tavily.
  - הסשן הבא של Claude Code יטען את `chen.md` כסוכן רשום. אז ההפעלה הראשונה תהיה `Agent(subagent_type: chen, ...)` ישירות.
  - הקובץ `chen/Memory/searches.md` ריק מ-entries כרגע. ה-Grep הראשון של חן יחזיר ריק — בסדר, היא תמשיך לחיפוש.
- **Related:** [[project-overview]], [[reuven-ceo]], [[yael-content-writer]], [[yuval-image-designer]], [[infrastructure]], [[skills-inventory]]
