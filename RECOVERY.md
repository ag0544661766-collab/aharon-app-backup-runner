# RECOVERY — aharon-app-backup-runner

נכתב במסגרת תיקוני דוח הביקורת 20.12.2026. לא שונה קוד אפליקציה.
שים לב: זהו מאגר ציבורי — אין לשמור כאן סודות, מפתחות, נתוני גיבוי או פרטי גישה.

## מה יש במאגר
רק שני דפי מידע: `index.html` ו-`privacy.html`. לפי תיאור המאגר אלה דפי מידע/פרטיות עבור סקריפט גיבוי פרטי. אין כאן סקריפט גיבוי, אין workflow מתוזמן, אין `package.json` ואין לוגים.

## מצב הגיבוי — אין ראיה שהוא רץ
- במאגר אין שום ראיה שגיבוי כלשהו רץ בפועל: לא קוד, לא תזמון, לא היסטוריית ריצות, לא יעד גיבוי ולא בדיקת שחזור.
- לכן אי אפשר לאשר מהמאגר שהנתונים מגובים, ויש להתייחס למצב כ"לא מאומת" עד לבדיקה ידנית.

## מה נדרש כדי לסגור את הפער
1. לתעד (במקום פרטי, לא במאגר הציבורי הזה): היכן הסקריפט רץ, מה מקורות הגיבוי ומה היעד, ובאיזה תזמון.
2. לתעד שמות משתני סביבה/מפתחות בלבד (בלי ערכים) והיכן הם שמורים.
3. להראות ריצה מוצלחת אחרונה עם תאריך, ולהפעיל התראה על כשל/אי-ריצה.
4. לבצע בדיקת שחזור אמיתית אחת מקובץ גיבוי לסביבת בדיקה, ולתעד את התוצאה והתאריך.
5. להחליט אם המאגר צריך להישאר ציבורי; אם יתווסף קוד או תיעוד תפעולי — להעביר למאגר פרטי.

## שחזור הדפים עצמם
לשכפל את המאגר מענף `main` ולפרסם את שני קבצי ה-HTML כאתר סטטי. CI לא נוסף: לאינטגרציית GitHub אין הרשאת workflows (403). ה-workflow המוצע מצורף למטה להוספה ידנית או אחרי מתן הרשאה. קבצי `.env*` ו-`.wrangler` חסומים כעת ב-`.gitignore`.

## CI מוצע (טרם נוסף — חסרה הרשאת workflows)
אין `package.json`, לכן בדיקה פשוטה בלבד. להוסיף כ-`.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main, "fix/**"]
  pull_request:
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Check HTML files are present and closed
        run: |
          python3 - <<'PYEOF'
          import glob, sys
          files = glob.glob("**/*.html", recursive=True)
          assert files, "no HTML files found"
          bad = [f for f in files if "</html>" not in open(f, encoding="utf-8", errors="ignore").read().lower()]
          print("HTML files:", files)
          sys.exit(1 if bad else 0)
          PYEOF
```
