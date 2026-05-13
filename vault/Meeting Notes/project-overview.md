# Project Overview — The5_Agents

## Overview

**The5_Agents** הוא פרויקט בנוי על Claude Code שמטרתו להפעיל צוות של סוכני AI להפקת תוכן.
הצוות מורכב מ-4 דמויות: **ראובן** (מנכ"ל ומתאם), **יעל** (כותבת תוכן), **יובל** (מעצב תמונות), ו**חן** (חוקרת).
ראובן מקבל את הבקשה מהמשתמש ומחליט את מי להפעיל מהצוות.

נכון לתאריך 2026-05-13 הפרויקט נמצא בשלב **infrastructure-only**: יש שלד תיקיות, הגדרות בסיסיות, ו-vault לזיכרון מתמשך — אך הסוכנים עצמם (יעל/יובל/חן) טרם הוגדרו כקובצי `agents/`. כל ה-skills שמותקנים כרגע הם vendored מ-Superpowers / Obsidian plugins.

הריפו נמצא ב-https://github.com/ofirkochva-cell/The-5-Agents.

## Open Questions

- מתי וכיצד ייווצרו קבצי הסוכנים `.claude/agents/yael.md`, `yuval.md`, `chen.md` — ומה הטון/המומחיות הספציפית של כל אחד?
- האם יוגדרו `.claude/commands/` (slash commands ייעודיים לפרויקט) או שהעבודה תתבצע דרך שיחה חופשית עם ראובן?
- מי ספק התמונות שיובל ישתמש בו (OpenAI / Replicate / Stability)?
- מי ספק החיפוש שחן תשתמש בו (Tavily / Brave / Serper / Perplexity)?

## Session Log

### 2026-05-13 — Vault scaffold ראשוני [shipped]
- **What was done:**
  - מופה כל מבנה הפרויקט (3 קבצים בבעלות המשתמש: `CLAUDE.md`, `.gitignore`, `.env.example`; 17 skills vendored; שלד `vault/.obsidian/` קיים).
  - נוצרו 8 קבצי vault ב-`vault/Meeting Notes/` לפי הפרוטוקול של `obsidian-vault-workflow`: `_index.md`, `project-overview.md`, `reuven-ceo.md`, `yael-content-writer.md`, `yuval-image-designer.md`, `chen-researcher.md`, `infrastructure.md`, `skills-inventory.md`.
  - עודכן `CLAUDE.md` עם סעיף "פרוטוקול עבודה — Obsidian Vault" שמורה להפעיל את הסקיל בתחילת/סוף כל משימה.
- **Decisions:**
  - גישה **מבוססת-נושאים** (לפי הסקיל) ולא קובץ-לקובץ — כל קובץ נושא מציג את הקבצים השייכים אליו.
  - יעל/יובל/חן קיבלו קובץ-נושא משלהם גם לפני שיש להם `agents/*.md` — זה ה-placeholder שיתמלא תוכן אמיתי כשהסוכן ייבנה.
  - skills-inventory הוא קובץ אחד שמרכז את כל 17 ה-skills בשורה לכל אחד, במקום קובץ-נושא לכל skill.
- **Notes / Caveats:**
  - אכיפת הסקיל כרגע מסתמכת על `CLAUDE.md` (נטען בכל סשן). אם הקפדה זו לא תספיק, נוכל להוסיף `UserPromptSubmit` hook ב-`.claude/settings.json`.
  - תיקיות `vault/Content Briefs/`, `vault/Publishing Log/`, `vault/Brand Guidelines/` טרם נוצרו — ייווצרו על-פי-דרישה כשתהיה משימה ראשונה מהקטגוריות האלה.
- **Related:** [[reuven-ceo]], [[yael-content-writer]], [[yuval-image-designer]], [[chen-researcher]], [[infrastructure]], [[skills-inventory]]
