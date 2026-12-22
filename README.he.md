<p align="center">
  <img src="assets/banner.svg" alt="project-lifecycle: סקיל ל-Claude לניהול פרויקטים גדולים כמו מקצוענים" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.fr.md">Français</a> · <b>עברית</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-skill_%26_plugin-0f766e" alt="Claude Code skill and plugin">
  <img src="https://img.shields.io/badge/claude.ai-compatible-0f766e" alt="claude.ai compatible">
  <img src="https://img.shields.io/badge/license-MIT-14213d" alt="MIT license">
  <img src="https://img.shields.io/badge/docs-EN%20%C2%B7%20FR%20%C2%B7%20HE-14213d" alt="Docs in English, French and Hebrew">
</p>

---

<div dir="rtl">

**project-lifecycle** הופך את Claude למנהל פרויקט מסודר. הוא מוביל פרויקט תוכנה או AI גדול דרך שישה שלבים, מהשיחה הראשונה עם הלקוח ועד שהמערכת באמת בשימוש. כל שלב מסתיים בתוצר כתוב, ו-Claude לא עובר לשלב הבא בלי האישור שלך.

הרעיון פשוט: **טעות בהתחלה עולה מסמך. טעות בסוף עולה פרויקט.**

## למה

סוכני קוד מבוססי AI הם מהירים. לפעמים מהירים מדי: הם מתחילים לכתוב קוד לפני שמישהו הסכים מה בונים, בשביל מי, ואיך מודדים הצלחה. בפיצ'ר קטן זה עובר. בפרויקט של לקוח, ככה תקציבים מתפוצצים.

הסקיל הזה מחזיר את מחזור חיי הפרויקט הקלאסי של פרויקטי מערכות מידע בארגונים, ומוסיף מעליו את הכללים שפרויקטי AI צריכים.

## ששת השלבים

| # | שלב | מה Claude עושה | תוצר |
|---|---|---|---|
| 1 | **ייזום ואפיון** | מבין את הצורך במילים של הלקוח, מתמחר את הבעיות ואת התועלות הצפויות, ממפה בעלי עניין, בודק היתכנות, קובע יעדי SMART ו-KPI, בודק אם בכלל צריך AI, בוחר בין תוכנת מדף לפיתוח, קובע את התכולה, ואז מאפיין הכול: HLD, אפיון טכני ואפיון מפורט (DD) לכל מודול | `01-brief.md`, `02-spec.md`, `02-tech-spec.md`, `modules/`, `integrations/` |
| 2 | **בנייה** | תוכנית עבודה שנשענת על הנחות עבודה כתובות, עם תלויות, אבני דרך, נתיב קריטי ודירוג סיכונים. מתחיל מודול רק כשהאפיון שלו מוכן. בונה קודם נתונים והרשאות, אחר כך לוגיקה בצד השרת, אחר כך מסכים, ו-AI אחרון | `03-work-plan.md` + קוד |
| 3 | **בדיקות** | בדיקות מסירה שמקושרות לכל דרישה באפיון, תרחישים צעד אחר צעד למה שהכי חשוב, בדיקות קבלה (UAT), סף לעלייה לאוויר, סט בדיקות ל-AI, והחלטת Go / No Go | `04-test-plan.md` |
| 4 | **הכנה לעלייה לאוויר** | טיוב והסבת נתונים, הדרכות, תוכנית Cutover, תוכנית Rollback, רציפות עסקית | `05-go-live.md` |
| 5 | **עלייה לאוויר** | מבצע את המעבר שלב אחרי שלב, ועוצר בתנאי ה-Rollback הראשון | `05-go-live.md` מסומן |
| 6 | **ליווי והטמעה** | מודד שימוש אמיתי מול ה-KPI, מתקן נקודות כאב, כותב הפקת לקחים | `06-lessons.md` |

לאורך כל הדרך: אישור בסוף כל שלב, יומן שינויי תכולה מול ה-SOW, ובקרה של תכנון מול ביצוע ברבע הדרך של הבנייה.

## אפיון שאפשר פשוט לבצע

בזמן הבנייה אף אחד לא אמור להמציא זמן תזכורת, הודעת שגיאה או חוק עסקי. לכן שלב 1 יורד עד הפרטים:

- **פיצ'רים**: צעדים, מצבים, חוקים עסקיים עם המספרים שלהם, מקרי קצה, קריטריוני קבלה.
- **מסכים**: שדות, בדיקות תקינות, כל המצבים (ריק, טעינה, שגיאה, חלקי, אידיאלי) והטקסטים המדויקים.
- **אוטומציות וסוכנים**: לוח זמנים ואזור זמן, תזכורות, אישור אנושי ומתי הוא פג, תקלות, מתג עצירה.
- **מערכות חיצוניות**: גישה, הנתונים שעוברים, מגבלות, עלות, ומה קורה כשהן לא זמינות.
- **אפיון טכני**: גרסאות מדויקות, איך החלקים מתחברים, מבנה הנתונים עד רמת העמודה, ואיפה נשמר כל סוד.
- **טקסטים**: מיילים, הודעות ונוסחים משפטיים, כתובים לפני הקוד.

אחר כך Claude מחפש את החורים, והופך כל אחד לשאלה קצרה עם המלצה. מודול נכנס לבנייה רק כשהוא **מוכן**: אפיון מלא, בלי שאלות פתוחות, ועם האישור שלך. אם בכל זאת חסר משהו בזמן הבנייה, Claude עוצר את החלק הזה, שואל, מעדכן את האפיון, ורק אז כותב קוד.

רמת הפירוט נקבעת לפי הסיכון: מה שלא רלוונטי מסומן N/A, עם הסיבה. בפרויקט של יותר משלושה חודשים בערך, הפירוט נכתב גרסה אחרי גרסה, כדי שלא יתיישן לפני שבונים אותו.

## כללים מובנים לפרויקטי AI

- קודם בודקים אם הצורך דורש אוטומציה, צ'אטבוט, סוכן או בן אדם. בוחרים את הפתרון הכי פשוט שעובד.
- ה-AI נכנס **אחרון**, עם חלופה בלי AI. אם המודל נופל, התהליך ממשיך.
- המודל מקבל רק את המידע שהוא צריך.
- ההרשאות נבדקות בקוד, אף פעם לא בפרומפט. *פרומפט הוא בקשה, לא הגנה.*
- הסוכן מציע ואדם מאשר, עד שהוא הוכיח את עצמו.
- סט בדיקות נבנה עם פיצ'ר ה-AI הראשון, ורץ אחרי כל שינוי.

## התקנה

### ב-Claude Code, כפלאגין (מומלץ)

</div>

```text
/plugin marketplace add belhassen-raphael99/claude-project-lifecycle
/plugin install project-lifecycle@project-lifecycle
```

<div dir="rtl">

### ב-Claude Code, כסקיל אישי

</div>

```bash
git clone https://github.com/belhassen-raphael99/claude-project-lifecycle.git
```

```bash
cp -r claude-project-lifecycle/skills/project-lifecycle ~/.claude/skills/
```

<div dir="rtl">

כדי לשתף אותו עם הצוות בפרויקט מסוים, מעתיקים את התיקייה ל-`.claude/skills/` בריפו ועושים commit.

### ב-claude.ai

מורידים את [`dist/project-lifecycle.zip`](dist/project-lifecycle.zip), ומעלים אותו ב-**Settings → Capabilities → Skills**.

## שימוש

פשוט מתארים את הפרויקט. הסקיל מופעל על משפטים כמו *"פרויקט חדש"*, *"בוא נאפיין"*, *"תכתוב אפיון"* או *"תכין את העלייה לאוויר"*. ב-Claude Code אפשר גם לקרוא לו ישירות:

</div>

```text
/project-lifecycle בוט וואטסאפ למעקב משלוחים לרשת של 40 חנויות על Dynamics 365
```

<div dir="rtl">

Claude יוצר את `docs/project/STATUS.md`, מתחיל בשלב 1, ושואל אותך את השאלות שרק הלקוח יכול לענות עליהן. הוא לא כותב קוד לפרודקשן עד שאישרת את האפיון.

**הפרויקט כבר באמצע?** תגיד לו. Claude קורא את הקוד, רושם את השלב האמיתי, ובונה מחדש רק את התוצרים שחסרים להמשך: תכולה, KPI, תוכנית בדיקות, תוכנית Rollback.

## מה הוא יוצר בפרויקט

</div>

```text
docs/project/
├── STATUS.md          current phase, approval gates, modules ready to build
├── 01-brief.md        need translated, problems and benefits in numbers, full cost, feasibility
├── 02-spec.md         goals, KPIs, AI or not, gap analysis, HLD, modules, NFRs, SOW
├── 02-tech-spec.md    stack, components, data model, access rules, secrets, threats
├── decisions.md       open questions and decisions
├── integrations/      one file per external system
├── modules/<module>/  the DD, module by module
│   ├── features.md    behaviour, states, rules, edge cases, acceptance criteria
│   ├── screens.md     fields, validation, states, texts
│   ├── automations.md schedule, approval and expiry, failures, kill switch
│   └── content.md     messages, legal wording
├── changes.md         scope changes and their impact
├── 03-work-plan.md    working assumptions, tasks, milestones, critical path, sprints, risks
├── evals.md           AI evaluation set
├── 04-test-plan.md    test frame, step-by-step scenarios, UAT, go-live threshold, Go / No Go
├── 05-go-live.md      migration, training, cutover, rollback, BCP
└── 06-lessons.md      KPIs vs results, lessons learned
```

<div dir="rtl">

## שאלות נפוצות

**זה רק לפרויקטי AI?** לא. מחזור החיים עובד לכל פרויקט תוכנה גדול. כללי ה-AI נכנסים לפעולה רק כשיש בפרויקט פיצ'רים של AI.

**זה מאט אותי?** בהתחלה, כן: שלב 1 ארוך יותר, כי שם סוגרים את הפרטים. לאורך הפרויקט, זה חוסך את השבועות שהולכים על לבנות מחדש את מה שלא היה צריך.

**באיזו שפה הוא כותב?** בשפה שלך. התוצרים נכתבים בשפת השיחה.

**זה קשור לטכנולוגיה מסוימת?** לא. זה עובד אותו דבר על Next.js ו-Supabase, על Azure ו-Dynamics 365, או על כל דבר אחר.

## תרומה

Issues ו-Pull Requests יתקבלו בשמחה: תבניות חדשות, צ'קליסטים טובים יותר, תרגומים. בבקשה לשמור את `SKILL.md` קצר וקונקרטי.

## רישיון

[MIT](LICENSE)

</div>
