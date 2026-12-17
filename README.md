# Wolt Watch – ניטור סטטוס מסעדות ב-Wolt

אפליקציית Android (ג'אווה, חבילה `com.woltwatch`) שעוקבת אחרי סטטוס פתיחה/סגירה של מסעדות ב-Wolt ושולחת התראות כאשר הסטטוס משתנה.

## מה האפליקציה עושה

- **מסך ראשי** (`MainActivity`): הוספת מסעדה לפי קישור דף ה-venue ב-Wolt, רשימת מעקב, שעות שקטות (טווח שעות), כפתור בדיקת התראה, ייצוא וייבוא הגדרות (קובץ JSON).
- **שירות רקע** (`FOREGROUND_SERVICE_SPECIAL_USE`) שבודק באופן תקופתי את סטטוס המסעדות, כולל `RECEIVE_BOOT_COMPLETED` להפעלה מחדש לאחר עלייה.
- **התראות** (`Notifier`) בשלוש דרכים:
  - ntfy (POST לכתובת ntfy)
  - טלגרם (Bot API `sendMessage`)
  - Webhook כללי (POST JSON)
- תמיכה ב-TLS עם מאגר תעודות מובנה (`res/raw/cacerts`) ועדכון פרוטוקולים למכשירים ישנים (`Tls.java`).
- הגדרות נשמרות ב-`SharedPreferences` (`Prefs`, `WatchStore`).

## Workflow לבדיקת API

`.github/workflows/api_checker.yml` – ה-workflow **Wolt probe** (הפעלה ידנית) מריץ את `wolt_probe.py` על קישור מסעדה (עם קו רוחב/אורך אופציונליים), שולף תשובות גולמיות מכמה נקודות קצה אפשריות של Wolt ומעלה אותן כ-Artifact בשם `wolt-responses`.

## בנייה

פרויקט Gradle סטנדרטי – פתחו ב-Android Studio ובנו APK, או השתמשו ב-GitHub Actions אם קיים workflow מתאים.
