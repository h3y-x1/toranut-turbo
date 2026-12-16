# חתול טורבו · Turbo Cat

**גרסה:** v9 · 16 בדצמבר 2026
**קישור חי:** https://h3y-x1.github.io/toranut-turbo/
**מאגר:** https://github.com/h3y-x1/toranut-turbo

## עברית

משחק ארקייד רטרו בסגנון "מנהרה" — חתול ג'ינג'י טייס, שלבים אינסופיים, ואחת לשלושה שלבים שלב בונוס במעגל מלא עם ניקוד כפול 3.

הדף נבנה לפי "מדריך לבניית דף באתר שלי v2":

- סרגל עליון אחיד (bar5): מתג יום/לילה, מתג שפה, לוגו, בית, תפריט ☰ — אותו סדר משמאל לימין, גם בעברית.
- תפריט נפתח אחד בלבד, ברוחב 290 (משחקים). פתיחת התפריט עוצרת את המשחק, וסגירתו ממשיכה.
- צבע אתר משלו ליום וללילה (ורוד־פטל / מג'נטה כהה), שלא חוזר באתרים האחרים.
- עברית קודם, אנגלית בלחיצה אחת (עב / EN), זכירה ב־localStorage תחת yaakov3h-lang ו־yaakov3h-theme.
- הכול נכנס במסך טלפון אחד, בלי גלילה. שטח המשחק ממורכז ומתכווץ לגובה הפנוי.
- קובץ אחד שעומד בפני עצמו: הלוגו מוטמע בתוך הקובץ (data URI), אין תלות בקבצים חיצוניים.

### התקנה
1. מעלים את `index.html` לשורש התיקייה של המשחק ב־Neocities (או לכל אחסון סטטי).
2. אין צורך בקבצי לוגו נוספים — הם מוטמעים. אם תרצה שהסרגל יטען את `logo-day.png` / `logo-night.png` מהתיקייה, אפשר להחליף את `data-day` / `data-night` בתגית `#logo`.
3. הדף לא נוגע בדף הבית ובדפים העצמאיים.

### שליטה
גוררים אצבע על המסך שמאלה/ימינה כדי לנווט; כפתור הדחיפה (») להאצה. `P` או Escape לעצירה.

## English

Retro arcade tunnel runner: a ginger cat pilot, endless stages, and every third stage a 13-second full-loop bonus at triple score.

Built to the site's own style guide (v2):

- One unified top bar (bar5) — theme, language, logo, home, ☰ menu — always in the same left-to-right order, even on Hebrew pages.
- A single dropdown menu (290px on games). Opening it pauses the game; closing resumes.
- Its own day and night colours, used by no other site.
- Hebrew first, English one click away (עב / EN), remembered in localStorage.
- Everything fits one phone screen, no scrolling.
- A single self-contained file: the logo is inlined as a data URI.

### Install
Upload `index.html` to the game's folder on Neocities (or any static host). No extra assets needed.

### Controls
Drag anywhere on the stage to steer; the » button boosts. `P` or Escape pauses.

## תמונת שיתוף (OG) · Share image

בחבילה שלושה קבצים: `index.html`, `og-image.jpg` (1200×630) ו־`README.md`.

**איפה להעלות:** את `index.html` ואת `og-image.jpg` לאותה תיקייה בדיוק (שורש התיקייה של המשחק ב־Neocities). התגים בדף מפנים אל `og-image.jpg` בנתיב יחסי, ולכן שם הקובץ חייב להישאר זהה.

**כדאי לעדכן נתיב מוחלט:** אחרי ההעלאה להחליף בתגים `og:image`, `og:image:secure_url` ו־`twitter:image` את `og-image.jpg` בכתובת מלאה, למשל `https://yaakov3h.neocities.org/games/toranut/og-image.jpg`, וגם את `og:url` בכתובת הדף. חלק מהרשתות דורשות כתובת מוחלטת.

**בדיקה:** אחרי ההעלאה אפשר לבדוק תצוגה מקדימה ב־Facebook Sharing Debugger או לשלוח את הקישור לעצמך ב־WhatsApp. אפשר גם להוסיף `?v=2` לכתובת כדי לעקוף מטמון.

**כפתור הבית:** `href="/"` בכל שלושת המקומות (לוגו, כפתור הבית ופריט "דף הבית" בתפריט) — כלומר לדף הבית של האתר. אם מעלים את המשחק לשורש, אין צורך בשינוי; אם הוא בתיקייה והאתר כולו צריך להישאר היעד, משאירים `/`.

### English

The package has three files: `index.html`, `og-image.jpg` (1200×630) and this README. Upload `index.html` and `og-image.jpg` to the same folder — the meta tags point at `og-image.jpg` by relative path, so keep the file name. After uploading, replace `og-image.jpg` in `og:image`, `og:image:secure_url` and `twitter:image` with the full URL, and set `og:url` to the page URL; some networks require absolute URLs. The home button, the logo and the "Home" menu item all use `href="/"`, which is the site's homepage.
