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
