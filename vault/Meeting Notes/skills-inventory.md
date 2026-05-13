# Skills Inventory — מצאי כל ה-Skills

## Overview

הקובץ הזה מרכז את כל ה-skills שמותקנים תחת `.claude/skills/`. **אף אחד מהם לא נכתב על ידי המשתמש** — כולם vendored מ-Superpowers ומ-Obsidian plugins. הסיבה לתעד אותם ב-vault: לדעת מה זמין מבלי לחפור בקבצים, ולאיזה מצב להפעיל מה.

נכון לתאריך 2026-05-13 — 17 skills זמינים.

## Skills מותקנים

### מ-Superpowers plugin (נכנסו בקומיט 2a4989d, tracked ב-git)

| Skill | למה הוא משמש |
|---|---|
| `brainstorming` | הפעלה לפני כל יצירה — מבהיר דרישות ועיצוב לפני קוד. |
| `dispatching-parallel-agents` | הפעלה כששתי משימות עצמאיות יכולות לרוץ במקביל. |
| `executing-plans` | הרצת תוכנית כתובה בסשן נפרד עם נקודות ביקורת. |
| `finishing-a-development-branch` | סיום ענף — מיזוג / PR / cleanup. |
| `receiving-code-review` | קבלת הערות code review עם בדיקה טכנית קפדנית. |
| `requesting-code-review` | בקשה ל-code review בסיום משימות / לפני merge. |
| `subagent-driven-development` | ביצוע תוכניות עם משימות עצמאיות בסשן הנוכחי. |
| `systematic-debugging` | טיפול בכל באג / כשל טסט / התנהגות לא צפויה. |
| `test-driven-development` | TDD — לפני כתיבת קוד implementation. |
| `using-git-worktrees` | יצירת workspace מבודד לפיצ'ר. |
| `using-superpowers` | חובה בתחילת כל שיחה — כיצד למצוא ולהשתמש ב-skills. |
| `verification-before-completion` | אימות לפני הצהרה שמשימה הושלמה — evidence before assertions. |
| `writing-plans` | כתיבת תוכנית implementation למשימה רב-שלבית. |
| `writing-skills` | יצירה / עריכת skills. |

### מ-Obsidian plugins (untracked ב-git כרגע)

| Skill | למה הוא משמש |
|---|---|
| `obsidian-markdown` | יצירה / עריכה של Obsidian-Flavored Markdown (wikilinks, callouts, frontmatter). |
| `obsidian-bases` | יצירה / עריכה של קובצי `.base` (database views עם filters ו-formulas). |
| `obsidian-vault-workflow` | **חיוני לפרויקט הזה** — הפרוטוקול לקריאה/כתיבה של ה-vault. נטען בכל משימה. |

## Open Questions

- האם להוסיף את 3 ה-skills של Obsidian ל-git? כרגע הם רק מקומיים אצל המשתמש.
- האם חסר skill ייעודי לכתיבה / מחקר / יצירת תמונות שיתאים ספציפית ל-3 חברי הצוות (יעל/חן/יובל)? אם כן — יש להוסיף ל-`.claude/skills/`.

## Session Log

### 2026-05-13 — תיעוד מצאי ראשוני [shipped]
- **What was done:**
  - מופו 14 skills שמגיעים מ-Superpowers (tracked ב-git) ו-3 skills של Obsidian (untracked).
  - תועד למה כל skill משמש בשורה אחת.
- **Decisions:**
  - לא נוצר קובץ-נושא נפרד לכל skill. סיבה: כל skill כבר מכיל `SKILL.md` משלו עם תיאור מלא, ויצירת 17 קבצי vault נפרדים תהיה כפילות מיותרת.
- **Notes / Caveats:**
  - שלוש ה-skills של Obsidian נמצאות מקומית ב-`.claude/skills/` אבל לא בקומיט אחרון של git — צריך להחליט אם להוסיף אותן.
  - הסקיל `obsidian-vault-workflow` מקבל **חשיבות מיוחדת** בפרויקט הזה כי הוא נאכף דרך `CLAUDE.md` בכל סשן.
- **Related:** [[project-overview]], [[reuven-ceo]], [[infrastructure]]
