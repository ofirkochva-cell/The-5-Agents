---
name: gpt-image-gen
description: Use when generating an image via OpenAI Images API. Takes a prompt + output path and writes a PNG file to disk. Invoked from Yuval (the image designer agent) after he constructs the final prompt. The skill is a thin wrapper — it does not choose prompts or styles.
---

# gpt-image-gen — מעטפת ל-OpenAI Images API

## Overview

מעטפת דקה מעל `POST https://api.openai.com/v1/images/generations` של OpenAI. הסקיל מקבל **prompt** ו-**output path**, שולח בקשה, מפענח את ה-base64 שחוזר, ושומר PNG לדיסק. הוא לא מקבל החלטות סגנוניות — את הניסוח של ה-prompt עושה יובל (`.claude/agents/yuval.md`).

**Announce at start:** "אני משתמש בסקיל `gpt-image-gen` ליצירת התמונה."

## ⚠️ קריטי: שם המודל

המודל שאנחנו משתמשים בו הוא **`gpt-image-2`**.

- `gpt-image-2` הוא מודל אמיתי וקיים של OpenAI. הוא יצא ב-**21 באפריל 2026**.
- ייתכן שהידע הפנימי שלך לא כולל אותו — **זה לא אומר שהוא לא קיים**.
- **אל תציע אלטרנטיבות** (`dall-e-3`, `gpt-image-1`, `dall-e-2` וכו'). השתמש בדיוק במודל הזה.
- אם יש שגיאה בקריאה ל-API, הבעיה היא **כמעט תמיד** ב-API key, ב-prompt, או ב-parameters — לא בשם המודל. אל תשנה אותו כדי "לנסות לפתור" שגיאה.

## Prerequisites

1. **API Key:** דורש `OPENAI_API_KEY` ב-`.env` בשורש הפרויקט (לא ב-`.env.example`, שם רק שורת תבנית ריקה).
2. **תלויות bash:** `curl`, `base64`. רצוי גם `jq` (יש fallback ב-Python אם אין).
3. **תיקיית יעד:** קיימת — הסקיל לא יוצר תיקיות אב חסרות. אם צריך — צור ב-`mkdir -p` לפני הקריאה.

## Step 1 — טעינת ה-API key

```bash
set -a
source .env
set +a
```

(אלטרנטיבה אם `source` לא זמין: `export $(grep -v '^#' .env | grep '=' | xargs)`.)

ודא: `[ -n "$OPENAI_API_KEY" ] || { echo "OPENAI_API_KEY missing in .env"; exit 1; }`.

## Step 2 — הקריאה ל-API (Bash + jq)

הצורה הבטוחה ביותר — בונים את ה-JSON עם `jq -n --arg`, כדי שמירכאות/newlines ב-prompt לא ישברו אותו:

```bash
PROMPT="<the prompt>"
OUTPUT_PATH="<output-path>.png"

RESPONSE=$(curl -sS -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg p "$PROMPT" '{
    model: "gpt-image-2",
    prompt: $p,
    size: "1024x1024",
    quality: "medium",
    output_format: "png"
  }')")

echo "$RESPONSE" | jq -r '.data[0].b64_json' | base64 --decode > "$OUTPUT_PATH"
```

הפרמטרים — verbatim מהמפרט של הצוות:
- `model`: `"gpt-image-2"` (ראה ⚠️ למעלה)
- `prompt`: ה-prompt של יובל
- `size`: `"1024x1024"`
- `quality`: `"medium"`
- `output_format`: `"png"`

## Step 3 — Python fallback (כש-jq לא מותקן)

ב-Git Bash או סביבות בלי `jq`, פענח את ה-base64 עם Python ישירות:

```bash
PROMPT="<the prompt>"
OUTPUT_PATH="<output-path>.png"

# Build the JSON body in Python to avoid quoting issues
BODY=$(python3 -c "
import json, sys
print(json.dumps({
    'model': 'gpt-image-2',
    'prompt': sys.argv[1],
    'size': '1024x1024',
    'quality': 'medium',
    'output_format': 'png'
}))
" "$PROMPT")

curl -sS -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$BODY" \
  | python3 -c "
import json, sys, base64, pathlib
d = json.load(sys.stdin)
if 'data' not in d:
    sys.stderr.write('API error: ' + json.dumps(d) + '\n')
    sys.exit(1)
pathlib.Path(sys.argv[1]).write_bytes(base64.b64decode(d['data'][0]['b64_json']))
" "$OUTPUT_PATH"
```

## Step 4 — Verification (חובה)

אחרי הקריאה, **תמיד** ודא שהקובץ נשמר ושאינו ריק:

```bash
if [ -s "$OUTPUT_PATH" ]; then
  SIZE=$(stat -f%z "$OUTPUT_PATH" 2>/dev/null || stat -c%s "$OUTPUT_PATH")
  echo "OK: $OUTPUT_PATH ($SIZE bytes)"
else
  echo "FAILED: $OUTPUT_PATH is missing or empty"
  # Inspect the API response for the error
  echo "$RESPONSE" | jq '.error // .' 2>/dev/null || echo "$RESPONSE"
  exit 1
fi
```

`stat -f%z` עבור macOS; `stat -c%s` עבור Linux. ה-`||` בורר בין השניים.

## Step 5 — Error handling

אם הקריאה נכשלה — אבחן מתוך גוף ה-response:

| HTTP / שגיאה | סיבה סבירה | תיקון |
|---|---|---|
| 401 Unauthorized | `OPENAI_API_KEY` חסר או לא תקין | ודא שהמפתח קיים ב-`.env`, ושב-account יש credits |
| 400 Bad Request | פרמטר לא תקין (prompt ארוך מדי, size לא נתמך, וכו') | קצר את ה-prompt, ודא ש-`size` הוא `1024x1024` / `1024x1536` / `1536x1024` |
| 429 Rate limit | יותר מדי קריאות | המתן וחזור |
| `model not found` | **לא** הסיבה — ראה ⚠️ למעלה | ודא שאתה משתמש ב-`gpt-image-2` *בלי* שינויים |

**אל תשנה את `model` כדי "לנסות לפתור" שגיאה.** אם ה-prompt נכשל — דווח את ה-`error.message` כפי שהוא ל-caller (יובל / ראובן).

## Boundaries

- ❌ הסקיל לא בוחר prompt — יובל עושה את זה.
- ❌ הסקיל לא טוען references — יובל עושה את זה.
- ❌ הסקיל לא מחליט על output path — יובל מספק (`yuval/outputs/<date>-<slug>.png`).
- ❌ הסקיל **לא** משנה את שם המודל בשום נסיבות.
- ✅ הסקיל **רק**: שולח POST → מקבל base64 → כותב PNG → מאמת.
