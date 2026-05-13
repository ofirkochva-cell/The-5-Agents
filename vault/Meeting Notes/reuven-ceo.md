# ראובן — המנכ"ל

## Overview

**ראובן** הוא המנכ"ל של הצוות והדמות שמדברת עם המשתמש. תפקידו לקבל בקשות, להבין מה נדרש, ולנתב את העבודה לחברי הצוות המתאימים (יעל/יובל/חן). הוא לא מבצע את העבודה עצמו — הוא מתאם.

נכון לעכשיו, "ראובן" מתבטא בפועל דרך הקובץ `CLAUDE.md` שבשורש הריפו, שמשמש כהוראות-העל של הפרויקט (ה-system prompt של ה-CEO). כל הגדרות הפרויקט והרשאות מקומיות נמצאות תחת `.claude/`.

## Files Owned

| קובץ | מה הוא עושה |
|---|---|
| `CLAUDE.md` | הוראות-העל של הפרויקט — מגדיר את ראובן, את הצוות, את מבנה התיקיות ואת פרוטוקול ה-vault. נטען אוטומטית בכל סשן Claude Code. |
| `.claude/settings.local.json` | הרשאות הרצה מקומיות (git, gh CLI וכו'). לא נכנס ל-git — חלק מ-`.gitignore`. |
| `.claude/agents/.gitkeep` | placeholder לתיקיית הסוכנים. עד שייווצרו קובצי `yael.md`/`yuval.md`/`chen.md`, התיקייה ריקה. |
| `.claude/commands/.gitkeep` | placeholder לתיקיית ה-slash commands של הפרויקט. ריקה כרגע. |

## Open Questions

- האם להפוך את ראובן ל-`.claude/agents/reuven.md` מפורש, או להשאיר אותו בתור ה-default persona דרך `CLAUDE.md`?
- האם להוסיף slash commands ייעודיים (לדוגמה `/write-post`, `/research-topic`) ב-`.claude/commands/`?

## Session Log

### 2026-05-13 — הקמת זהות ראובן בתוך ה-vault [shipped]
- **What was done:**
  - תיעוד תפקידו של ראובן וקובצי הניהול שלו (`CLAUDE.md`, `settings.local.json`, placeholders של `agents/` ו-`commands/`).
  - חיבור wikilinks לכל שלושת חברי הצוות שראובן מנתב אליהם.
- **Decisions:**
  - **לא** נוצר קובץ `agents/reuven.md` נפרד — `CLAUDE.md` משחק את התפקיד של "ה-system prompt של ראובן" כל עוד מנוע הניתוב לא מורכב יותר.
- **Notes / Caveats:**
  - העלאת הקוד הראשונית ל-GitHub והוספת `.env.example` בוצעו תחת שם המשתמש `Ofir Kochva` (`ofirkochva-cell@users.noreply.github.com`).
- **Related:** [[project-overview]], [[yael-content-writer]], [[yuval-image-designer]], [[chen-researcher]], [[infrastructure]], [[skills-inventory]]

### 2026-05-13 — פרוטוקול תיאום yael→yuval נוסף ל-CLAUDE.md [shipped]
- **What was done:**
  - נוסף קטע "תהליך משולב — יעל + יובל (מאמרים עם תמונות)" ב-CLAUDE.md, מתחת לרשימת הצוות. הקטע מתאר את ה-7 שלבים שראובן עושה כשמתקבלת בקשה למאמר עם תמונות: הפעלת יעל → קבלת `{{IMAGE_NEEDED}}` placeholders → grep לחילוץ → הפעלת יובל פר תיאור → העתקה ל-`Output/images/<base>-<N>.png` → החלפת placeholders ב-MD/HTML → verification ודיווח.
  - הוסף ליובל triggers (HE+EN) ברשימת הצוות.
  - עודכן "מבנה התיקיות" לכלול את `Content/`, `Output/`, `yael/reference/`, `yuval/reference/`, `yuval/outputs/`.
- **Decisions:**
  - **ראובן הוא ה-integrator הבלעדי** — לא יעל ולא יובל מחליפים placeholders בעצמם. זה שומר על הפרדת תפקידים נקייה.
  - **התמונות מועתקות ל-`Output/images/`** (ולא מקושרות ל-`yuval/outputs/`) — שומר על HTML standalone שאפשר לפתוח בדאבל-קליק.
  - **הפעלת יובל פעם אחת לכל placeholder** (לא batch) — מאפשר reference scan וניסוח prompt לכל תמונה בנפרד.
- **Notes / Caveats:**
  - אם המאמר לא דורש תמונות (יעל החזירה "לא נדרשו תמונות") — ראובן מדלג על שלבים 4-6 ומסיים. הקטע ב-CLAUDE.md מתחיל מ"כשמתקבלת בקשה ליצירת מאמר שכולל תמונות".
  - הפיצ'ר תלוי באמינות יעל בזיהוי מיקומים נכונים. אם נראה ש-placeholders נופלים במקומות לא מועילים — להוסיף הנחיות חדות יותר ל-yael.md.
- **Related:** [[yael-content-writer]], [[yuval-image-designer]]

### 2026-05-13 — full orchestration flow (Chen→Yael→Yuval) ב-CLAUDE.md [shipped]
- **What was done:**
  - הוסף "תהליך מלא — חן → יעל → יובל (תוכן חדש מהאינטרנט)" כקטע ראשון תחת "תהליכי עבודה". זה מחליף את הקטע הצר הקודם ("תהליך משולב — יעל + יובל").
  - הקטע הקודם נשמר כ-"תהליך שכתוב — יעל (+ יובל לתמונות)" כתת-מסלול שמשמש גם כשהמקור הגיע מחן וגם כשהונח ידנית ב-`Content/`.
  - הוסף טבלת "דוגמאות לניתוב" עם 4 תרחישים שכיחים — עוזר לראובן להחליט באיזה מסלול לעלות בלי לחשוב מאפס בכל בקשה.
  - הוסף חן לרשימת הצוות עם triggers (HE+EN).
- **Decisions:**
  - **שני מסלולים נפרדים** (לא מיזוג בלתי-תנאי) — מאפשר ניתוב מדויק: אם המשתמש רק רוצה למצוא מאמר, חן בלבד; אם רוצה לפרסם, ראובן ממשיך אוטומטית ליעל ויובל בלי לבקש אישור נוסף.
  - **טבלת דוגמאות** — היבט תיעוד שיעבוד גם בלי שראובן יזכור את כל הניואנסים. כל שורה ממפה ניסוח-טיפוסי למסלול.
- **Notes / Caveats:**
  - הזרימה האוטומטית (חן→יעל→יובל בלי לעצור באמצע) מאמינה שחן תחזיר מקור איכותי. אם חן לא מוצאת מקור טוב — היא דווח לראובן והוא יחליט אם להמשיך עם משהו בינוני או לחזור למשתמש.
- **Related:** [[chen-researcher]], [[yael-content-writer]], [[yuval-image-designer]]
