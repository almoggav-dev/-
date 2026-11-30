# סוכן AI אישי - סדר בראש (Telegram + Gemini + Google Calendar)

## שלב 1: הוצאת המפתחות
1. **GEMINI_API_KEY**: מ-Google AI Studio (`aistudio.google.com/apikey`).
2. **TELEGRAM_BOT_TOKEN**: מ-`@BotFather` בטלגרם (`/newbot`).
3. **ALLOWED_TELEGRAM_USER_ID**: מ-`@userinfobot` בטלגרם.
4. **Google Calendar (Client ID, Client Secret, Refresh Token)**:
   - הפעל `Google Calendar API` ב-Google Cloud Console.
   - צור OAuth Client ID מסוג Web Application עם Redirect URI: `https://developers.google.com/oauthplayground`.
   - הוצא Refresh Token דרך `developers.google.com/oauthplayground` עבור ההרשאה `https://www.googleapis.com/auth/calendar.events`.

## שלב 2: העלאה ל-GitHub ול-Render
1. חלץ את קובץ ה-ZIP והעלה את כל הקבצים ל-Repository פרטי ב-GitHub (קובץ `.gitignore` כבר מגן עליך מהעלאת מפתחות).
2. היכנס ל-`render.com` -> בחר **New > Blueprint** (או Web Service), חבר את ה-Repository שלך – קובץ `render.yaml` יגדיר הכל אוטומטית!
3. הזן את 6 המשתנים (Environment Variables) ולחץ Deploy.
