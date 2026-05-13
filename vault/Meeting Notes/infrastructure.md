# Infrastructure — תשתית הפרויקט

## Overview

הנושא הזה מרכז את כל קבצי התשתית שלא שייכים ספציפית לאחד מחברי הצוות: ניהול secrets, git, הגדרות Obsidian, והרשאות מקומיות. אלה הקבצים ש"מחזיקים את הפרויקט עומד" אבל לא נוגעים לתוכן עצמו.

## Files Owned

| קובץ | מה הוא עושה | סטטוס ב-git |
|---|---|---|
| `.env.example` | תבנית למשתני סביבה. מתעדת אילו API keys נדרשים: `ANTHROPIC_API_KEY`, ספקי תמונות (`OPENAI_API_KEY` / Replicate / Stability), ספקי חיפוש (`TAVILY_API_KEY` / Brave / Serper), ו-`APP_ENV`. הקובץ עצמו ריק מערכים — רק תבנית. | tracked |
| `.env` | משתני הסביבה האמיתיים עם המפתחות. **לעולם לא ב-git** — מוגן ע"י `.gitignore`. | ignored (קיים מקומית) |
| `.gitignore` | מגדיר מה לא ייכנס ל-git: `.env`, `.env.local`, `.env.*.local`, `.claude/settings.local.json`, `.DS_Store`. | tracked |
| `.claude/settings.local.json` | הרשאות הרצה מקומיות של Claude Code (אילו פקודות bash מותרות בלי שאילתה). אישי למפתח — לא ב-git. | ignored |
| `vault/.obsidian/app.json` | קונפיגורציית האפליקציה של Obsidian (תצוגה, hotkeys). | tracked |
| `vault/.obsidian/appearance.json` | הגדרות מראה (theme, font). | tracked |
| `vault/.obsidian/core-plugins.json` | רשימת הפלאגינים הליבתיים שמופעלים ב-vault. | tracked |
| `vault/.obsidian/workspace.json` | מצב חלונות אחרון של Obsidian (איזה קובץ פתוח וכו'). | tracked |

## Open Questions

- האם להוסיף `.env.local` או `.env.development` כתבניות נפרדות לסביבות שונות?
- האם להעלות את `vault/.obsidian/workspace.json` ל-`.gitignore`? הוא משתנה כל פעם שמישהו פותח Obsidian — יכול ליצור רעש ב-diff.

## Session Log

### 2026-05-13 — תיעוד תשתית ראשוני [shipped]
- **What was done:**
  - תועדו 8 קבצי התשתית הפעילים בפרויקט: `.env.example`, `.env` (local), `.gitignore`, `settings.local.json`, ו-4 קבצי `.obsidian/`.
  - הובהר מי tracked ב-git ומי ignored.
- **Decisions:**
  - `.env` ו-`settings.local.json` נשארים מחוץ ל-git לפי `.gitignore` הקיים — זה הסטנדרט.
- **Notes / Caveats:**
  - בקומיט `904bf74` הוסף `.env.example` והורחב `.gitignore` כדי לכסות `.env*.local`.
  - האימות מול GitHub מבוצע דרך `gh` CLI (הותקן ב-Homebrew ב-2026-05-13) שמתפקד כ-credential helper של git.
- **Related:** [[project-overview]], [[reuven-ceo]], [[yuval-image-designer]], [[chen-researcher]], [[skills-inventory]]
