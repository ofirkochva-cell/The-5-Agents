# Skills Inventory — מצאי כל ה-Skills

## Overview

הקובץ הזה מרכז את כל ה-skills שמותקנים תחת `.claude/skills/`. **אף אחד מהם לא נכתב על ידי המשתמש** — כולם vendored מ-Superpowers, מ-Obsidian plugins, או מ-`anthropics/skills`. הסיבה לתעד אותם ב-vault: לדעת מה זמין מבלי לחפור בקבצים, ולאיזה מצב להפעיל מה.

נכון לתאריך 2026-05-13 — 19 skills זמינים (כולל אחד מותאם לצוות).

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

### מ-Obsidian plugins (tracked ב-git מ-2026-05-13)

| Skill | למה הוא משמש |
|---|---|
| `obsidian-markdown` | יצירה / עריכה של Obsidian-Flavored Markdown (wikilinks, callouts, frontmatter). |
| `obsidian-bases` | יצירה / עריכה של קובצי `.base` (database views עם filters ו-formulas). |
| `obsidian-vault-workflow` | **חיוני לפרויקט הזה** — הפרוטוקול לקריאה/כתיבה של ה-vault. נטען בכל משימה. |

### מ-`anthropics/skills` (tracked ב-git מ-2026-05-13)

| Skill | למה הוא משמש |
|---|---|
| `skill-creator` | יצירה, עריכה ואופטימיזציה של skills חדשים. כולל הרצת evals ומדידת ביצועים. הותקן ידנית מ-https://github.com/anthropics/skills בגלל שאין `claude` CLI במכונה. |

### Custom (נכתבו לצוות הזה)

| Skill | למה הוא משמש |
|---|---|
| `gpt-image-gen` | מעטפת ל-OpenAI Images API (`gpt-image-2`). מקבל prompt + output-path, מחזיר PNG. בשימוש של יובל. דורש `OPENAI_API_KEY` ב-`.env`. |

## Open Questions

- האם חסר skill ייעודי לכתיבה / מחקר / יצירת תמונות שיתאים ספציפית ל-3 חברי הצוות (יעל/חן/יובל)? אם כן — יש להוסיף ל-`.claude/skills/`. כעת יש לנו את `skill-creator` שיכול לעזור ביצירה.
- האם להתקין את Claude Code CLI בעתיד כדי שפקודות `claude plugin install` יעבדו? כרגע התקנת skills היא ידנית.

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

### 2026-05-13 — התקנת skill-creator ב-project scope [shipped]
- **What was done:**
  - נוצר sparse clone של `anthropics/skills` והעתקנו את `skills/skill-creator/` לתוך `.claude/skills/skill-creator/` של הפרויקט (248K, כולל `SKILL.md`, `agents/`, `assets/`, `eval-viewer/`, `references/`, `scripts/`, `LICENSE.txt`).
  - אומת ב-system reminder של רשימת ה-skills: `skill-creator` מופיע **בלי** הקידומת `anthropic-skills:` — מה שמאשר שהוא נטען כ-project-scoped (גובר על הגרסה ברמת ה-plugin).
- **Decisions:**
  - **התקנה ידנית במקום `claude plugin install`** — ה-CLI של Claude Code לא מותקן במכונה (רק Claude.app), ולכן הפקודה שהמשתמש ביקש (`claude plugin install skill-creator@claude-plugins-official --scope project`) לא הייתה ישימה. ההעתקה הידנית משיגה אותה תוצאה.
  - נשמר כל מבנה התת-תיקיות המקורי (agents/assets/eval-viewer/references/scripts) כי הם נדרשים ל-evals ול-skill optimization.
- **Notes / Caveats:**
  - אם בעתיד יותקן `claude` CLI, תהיה כפילות פוטנציאלית — צריך להחליט אם להמשיך לתחזק את `skill-creator` כ-vendored ב-git או להסיר ולעבור ל-plugin install.
- **Related:** [[project-overview]], [[reuven-ceo]]

### 2026-05-13 — הוספת custom skill: gpt-image-gen [shipped]
- **What was done:**
  - נוצר `.claude/skills/gpt-image-gen/SKILL.md` — מעטפת דקה ל-OpenAI Images API (model `gpt-image-2`). זה הסקיל המותאם הראשון של הצוות (לא vendored).
  - הסקיל משמש את הסוכן יובל (`.claude/agents/yuval.md`). יובל מנסח את ה-prompt; הסקיל רק שולח, מפענח base64, ושומר PNG.
- **Decisions:**
  - **מודל קבוע: `gpt-image-2`** (יצא 21 באפריל 2026). תועד אזהרה מפורשת בסקיל לא להציע אלטרנטיבות גם אם הידע הפנימי לא כולל אותו.
  - **שני נתיבי decode:** Bash + jq (ראשי), Python (fallback ל-Git Bash או סביבות חסרות jq).
- **Related:** [[yuval-image-designer]], [[infrastructure]]
