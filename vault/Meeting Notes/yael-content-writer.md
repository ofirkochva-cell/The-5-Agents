# יעל — כותבת התוכן

## Overview

**יעל** היא חברת הצוות האחראית על שכתוב טקסטים בסגנון של הפרויקט: עריכה, ניסוח מחדש, פישוט, סיכום, ותרגום (כשמתבקש). ראובן מנתב אליה משימות תוכן.

נכון לתאריך 2026-05-13, יעל **מוגדרת כ-sub-agent בפועל** ב-`.claude/agents/yael.md`. ה-flow שלה: שולפת מאמר גלם מ-`Content/`, טוענת סגנון מ-`yael/style-guide.md` ו-`yael/reference/` (אם קיימים), משכתבת, ושומרת שני קבצים ב-`Output/` — Markdown נקי ו-HTML עצמאי ומעוצב לקריאה. ברירת מחדל כשאין style-guide: שמירה על שפת המקור, פישוט שפה, וקיצור משפטים מסורבלים.

הסוכן מצומצם בכלים (`Read, Write, Edit, Glob, Grep` בלבד) — אין לו Bash, WebSearch, או API. כל משימה שדורשת מידע חיצוני חוזרת לראובן והוא ינתב לחן.

## Files Owned

| קובץ | מה הוא עושה |
|---|---|
| `.claude/agents/yael.md` | הגדרת ה-sub-agent של יעל — frontmatter עם trigger keywords (HE+EN), tools מצומצמים, ו-system prompt בעברית עם flow של 5 שלבים. |
| `yael/style-guide.md` *(טרם נוצר)* | source of truth של הסגנון. ייווצר על ידי המשתמש בנפרד. |
| `yael/reference/` | תיקייה לדוגמאות טקסטים בסגנון שלנו. ריקה כרגע (`.gitkeep` בלבד). |
| `Content/` | תיקיית הקלט — מאמרי גלם שממתינים לשכתוב. ריקה כרגע. |
| `Output/` | תיקיית הפלט — שתי גרסאות (`.md` + `.html`) לכל מאמר משוכתב. ריקה כרגע. |

## Skills / Tools רלוונטיים

- כלים מובנים של Claude Code: `Read, Write, Edit, Glob, Grep` (אלה הכלים היחידים שמותרים לסוכן).
- הסוכן לא משתמש ב-skills חיצוניים כרגע — הוא עצמאי.

## Open Questions

- **לאחר ההפעלה הראשונה (CRM article, 2026-05-13):** האם הסגנון של ה-default behavior מספיק טוב, או שצריך להגדיר `yael/style-guide.md` כדי לכוונן טון, אורך פסקאות, ושימוש בכותרות? השכתוב הראשון נראה תקין אבל לא נבחן מול ציפיות מפורשות.
- **מגבלת runtime:** קובץ סוכן שנוצר באמצע סשן (`.claude/agents/yael.md`) לא נטען ל-Agent tool עד אתחול הסשן הבא. הפעלה ראשונה בוצעה דרך `general-purpose` עם attach ל-yael.md. צריך לוודא שמסשן הבא — `subagent_type: yael` יעבוד ישירות.
- האם בעתיד יידרש slash command ייעודי (לדוגמה `/rewrite`) ב-`.claude/commands/`, או שהפניה דרך ראובן (trigger keywords) מספקת?
- אם יידרש תרגום ביוזמת יעל (לא רק כשמתבקש מפורשות) — צריך להוסיף הנחיה ל-style-guide.
- האם להוסיף שלב המרה אוטומטי בצד יעל ל-RTF/DOCX/PDF (כרגע ראובן ממיר ב-Bash לפני שמעביר ליעל)?

## Session Log

### 2026-05-13 — Placeholder לפני יצירת הסוכן [planned]
- **What was done:**
  - נוצר קובץ נושא ב-vault כדי שתהיה כתובת מרכזית לכל ההחלטות על יעל.
  - תועדו הקבצים העתידיים שלה והשאלות הפתוחות.
- **Decisions:**
  - הוחלט ליצור קובץ-נושא גם לפני שיש agent ממשי — כדי שהמתאר/הטון/השאלות הפתוחות ייאספו במקום אחד.
- **Notes / Caveats:**
  - שום קוד או agent ממשי לא נכתב — זה כרגע מסמך scope בלבד.
- **Related:** [[project-overview]], [[reuven-ceo]], [[chen-researcher]], [[infrastructure]], [[skills-inventory]]

### 2026-05-13 — יצירת sub-agent יעל [shipped]
- **What was done:**
  - נוצר `.claude/agents/yael.md` — sub-agent בפורמט Claude Code standard עם YAML frontmatter (`name: yael`, description עם trigger keywords HE+EN, `tools: Read, Write, Edit, Glob, Grep`).
  - System prompt בעברית עם flow של 5 שלבים: טעינת סגנון → שליפת מאמר → שכתוב → שמירה כפולה (MD+HTML) → דיווח לראובן.
  - נוצרו 4 תיקיות עבודה: `yael/`, `yael/reference/`, `Content/`, `Output/` — כל אחת עם `.gitkeep`.
  - עודכן `CLAUDE.md` בסעיף "הצוות שלי" — נוספו trigger keywords ליעל בעברית ובאנגלית, כדי שראובן יוכל לזהות מתי לנתב אליה.
- **Decisions:**
  - **כלים מצומצמים** (`Read, Write, Edit, Glob, Grep`) — בלי Bash/WebSearch/API. סיבה: שמירה על בידוד תפקידי. אם משהו דורש מחקר → חוזר לראובן → חן.
  - **שני פלטים** (MD + HTML) בכל שכתוב — ה-HTML מעוצב עם תבנית CSS עשירה, רוחב מקסימלי 720px, RTL אוטומטי, וטיפוגרפיה קריאה. השאיפה: דאבל-קליק → קריאה בהנאה.
  - **default behavior כשאין style-guide:** שמירה על שפת המקור (יעל לא מתרגמת מיוזמתה), פישוט שפה, וקיצור משפטים. תרגום רק כשמתבקש מפורשות.
  - **השארת מותגים בתוך הסיפור** ("אני משתמש ב-Notion") — חלק מהתוכן. **הסרת קישורים, CTAs, והפניות לבלוג/ניוזלטר של המחבר המקורי** — חלק מההיגיינה של שכתוב.
  - **Model: ברירת מחדל** — לא ציינו `model` ב-frontmatter; הסוכן יורש את ה-model הפעיל של הסשן.
- **Notes / Caveats:**
  - `yael/style-guide.md` עוד לא קיים — המשתמש יוסיף אותו בנפרד. עד אז יעל פועלת ב-default behavior.
  - `yael/reference/` ריקה — דוגמאות יוסיף המשתמש לפי הצורך.
  - ההפעלה הראשונה תהיה מבחן אמת לסגנון הברירת-מחדל; כדאי לתעד פערים אחרי הריצה הראשונה.
- **Related:** [[project-overview]], [[reuven-ceo]], [[chen-researcher]], [[infrastructure]], [[skills-inventory]]

### 2026-05-13 — הפעלה ראשונה של יעל: שכתוב מאמר CRM [shipped]
- **What was done:**
  - מאמר ראשון בפועל: `Content/test_ref.rtf` (56KB) → ראובן המיר ב-`textutil` ל-`Content/test_ref.txt` → יעל שכתבה והפיקה `Output/test_ref.md` (159 שורות, 13.8KB) ו-`Output/test_ref.html` (198 שורות, 17.3KB).
  - השכתוב כלל: כותרת H1 ברורה ("מה זה מערכת CRM, ולמה כל עסק צריך אחת"), היררכיית H2/H3 מסודרת כולל שאלות-תשובות, פישוט משפטים מסורבלים, הסרת CTA סופי ("תכתבו לי כמה עזר"), שמירה על אזכורי מותגים בתוך הסיפור (Make, הפיצרייה בשוהם, "איתי זרם").
  - ה-HTML יצא עם `lang="he" dir="rtl"` ועם תבנית ה-CSS העשירה מה-system prompt — typography עם Heebo/Assistant fallbacks, רוחב מקסימלי 720px, blockquote עם accent כחול.
- **Decisions:**
  - **המרת RTF נעשתה בצד ראובן, לא בצד יעל** — יעל לא רואה Bash, ו-`Read` שלה לא מתמודד טוב עם RTF binary. ראובן עשה `textutil -convert txt -encoding UTF-8`. גישה זו טובה לטווח קצר; אם נראה הרבה RTF/DOCX/PDF, שווה להחליט אם להוסיף שלב המרה אוטומטי בצד ראובן או להרחיב את כלי יעל.
  - **הפעלה ראשונה דרך `general-purpose`** — קובץ הסוכן `yael.md` נוצר בתוך הסשן הזה, ו-Claude Code סורק את `.claude/agents/` רק בתחילת הסשן. כדי לא לעכב את המשתמש, ראובן צירף את ה-yael.md כקובץ ל-`general-purpose` agent עם ההנחיות הספציפיות. ההתנהגות זהה לסוכן ייעודי.
  - **default behavior עבד** — אין style-guide ואין reference. יעל שמרה על עברית, פישטה משפטים, הסירה CTAs. תוצאה תקינה ויזואלית; עומק האיכות הסגנונית ייבחן רק מול ציפיות מפורשות (כשייווצר style-guide).
- **Notes / Caveats:**
  - `Content/test_ref.rtf` נשאר ב-`Content/` ליד ה-TXT. צריך להחליט אם לנקות את ה-Content/ אחרי שכתוב או להשאיר את המקורות לארכיון.
  - הסשן הבא של Claude Code אמור לטעון את `yael.md` כסוכן רשום. אז ההפעלה הבאה תוכל להיות `Agent(subagent_type: yael, ...)` ישירות.
- **Related:** [[project-overview]], [[reuven-ceo]]

### 2026-05-13 — הוספת placeholder לתמונות עבור handoff ליובל [shipped]
- **What was done:**
  - הוסף תת-סעיף בשלב 3 של ה-system prompt: תוך כדי כתיבה, יעל מסמנת מקומות שצריך תמונה בפורמט `{{IMAGE_NEEDED: "<תיאור מפורט>"}}` — בעברית, paragraph נפרד, גם ב-MD וגם ב-HTML (עטוף ב-`<p>`).
  - הוסף לדיווח הסופי (שלב 5): רשימה ממוספרת של ה-placeholders שהושארו, כדי שראובן יוכל להעביר אותן ליובל אחת-אחת.
  - עודכן קטע "גבולות": אסור ליעל ליצור תמונות בעצמה — היא רק מסמנת.
- **Decisions:**
  - **מקסימום 3 placeholders למאמר רגיל** — כדי לא להציף את הפלט בתמונות שלא נדרשות.
  - **התיאור בעברית** — שפת העבודה של הצוות. יובל מתרגם לאנגלית לפני הקריאה ל-API.
  - **ראובן הוא ה-integrator** — יעל לא מנסה להחליף את ה-placeholders בעצמה. ראובן מחליף אחרי שיובל מחזיר.
- **Notes / Caveats:**
  - יעל לא רואה את ה-image generation pipeline. אם יובל ייכשל, ראובן יודיע למשתמש; יעל לא יודעת ולא יכולה לתקן.
- **Related:** [[yuval-image-designer]], [[reuven-ceo]]
