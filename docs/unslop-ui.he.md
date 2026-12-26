<div dir="rtl">

# Unslop UI: הוראות לסוכן שבונה ממשקים

הקובץ מיועד לסוכן AI שכותב או מתקן ממשק משתמש. מטרתו למנוע את הסימנים שגורמים לממשק להיראות כאילו AI ייצר אותו בלי מחשבה. בכל כלל יש סימן לזיהוי, תיקון, דוגמת קוד וחריגים.

## העיקרון

כל אלמנט על המסך צריך לעשות עבודה. לפני שמשאירים או מוסיפים משהו, שואלים:

> אם אמחק את זה, האם המשתמש יטעה, ייתקע או יחסר לו מידע להחלטה?

אם התשובה היא לא, מוחקים. ברירת המחדל היא להוריד, לא להוסיף.

## סדר העבודה

1. **לפני הקוד:** כתוב משפט אחד: מי משתמש במסך ומה הפעולה העיקרית שלו. אם אי אפשר להסיק את זה מהבקשה או מהקוד, שאל.
2. **בנה** לפי עשרת הכללים.
3. **סבב ביקורת:** עבור על התוצאה ומחק עוד (כלל 5).
4. **בדוק** מול רשימת הבדיקה שבסוף הקובץ. אם יש לך דפדפן, צלם את המסך ובדוק את הצילום, לא רק את הקוד.
5. **דווח** בקצרה מה מחקת ומה השארת בספק.

## גבולות

- בקשה מפורשת של המשתמש, או design system שכבר קיים בפרויקט, גוברים על הקובץ הזה.
- במוצר קיים, אל תסיר יכולת שעובדת (סינון, נתונים, פעולה) בלי אישור. הצע את ההסרה והסבר.
- לעולם אל תמחק בשם הניקיון: הודעות שגיאה, אזהרה לפני פעולה בלתי הפיכה, מחיר ותנאים, טקסט משפטי, `label` של שדה, או טקסט לקורא מסך.

## עשרת הכללים

### כלל 1: בלי פס צבעוני בצד הכרטיס

*No colored left borders*

**סימן לזיהוי:** כרטיסים או שורות עם פס צבע עבה בצד אחד, לרוב צבע שונה לכל שורה. בממשק עברי הפס מופיע מימין.

**בדוגמה:** חמש הזמנות של מאפייה, כל אחת עם פס בצבע אחר (כחול, כתום, ירוק, סגול, אדום). הצבעים לא מייצגים דבר. בתיקון הפסים נעלמו, וכל השאר זהה.

**למה:** צבע נקרא כקוד. המשתמש מנסה לפענח מה ההבדל בין כחול לכתום, ואין הבדל.

**מה לעשות:** הסר את הפס. הפרד בין שורות ברווח, ברקע אחיד עדין או בקו דק.

</div>

```css
/* BEFORE */
.order { background: #f3f3f2; border-inline-start: 6px solid var(--random-color); }

/* AFTER */
.order { background: #f3f3f2; border-radius: 8px; padding: 14px 16px; }
```

<div dir="rtl">

**חריג:** צבע עם משמעות קבועה שהמשתמש מכיר, למשל צבע של יומן. גם אז, אל תסתמך על צבע בלבד.

### כלל 2: למחוק טקסט מיותר

*Delete extra text*

**סימן לזיהוי:** משפט הסבר מתחת לכותרת, לשדה או לכפתור, שחוזר במילים אחרות על מה שכבר כתוב בהם.

**בדוגמה:** טופס ייצוא תנועות. מתחת ל־`Account` נכתב "בחר את החשבון שממנו תרצה לייצא", ומתחת לכפתור נכתב שלחיצה עליו תתחיל את הייצוא. בתיקון נשארו הכותרת, שלוש התוויות, השדות והכפתור.

**למה:** טקסט שלא מוסיף מידע מלמד את המשתמש לדלג על טקסט, גם על הטקסט החשוב.

**מה לעשות:** השאר תווית קצרה וברורה. אם צריך הסבר כדי להבין את התווית, שפר את התווית.

</div>

```html
<!-- BEFORE -->
<label for="account">Account</label>
<p class="hint">Choose the account you would like to export transactions from.</p>
<select id="account">...</select>

<!-- AFTER -->
<label for="account">Account</label>
<select id="account">...</select>
```

<div dir="rtl">

**חריג:** השאר טקסט שמוסיף מידע שאי אפשר לנחש: פורמט נדרש, מגבלה, עלות או תוצאה של הפעולה.

### כלל 3: לא לפתוח חלון מתוך חלון

*Never nest modals*

**סימן לזיהוי:** פעולה בתוך `modal` פותחת `modal` נוסף.

**בדוגמה:** יומן שבו `New event` פותח את `Add guests`, שפותח את `Create group`, שפותח את `Discard this group?`. ארבע שכבות. בתיקון יש חלון אחד, ומוסיפים אורחים בהקלדה ישירות בשדה `Guests`.

**למה:** בכל שכבה המשתמש מאבד את ההקשר, ולא ברור מה ייסגר ומה יישמר כשלוחצים על ביטול.

**מה לעשות:** לכל היותר חלון אחד פתוח. בחר חלופה לפי הסדר:

1. פעולה בתוך השדה עצמו (הקלדה, בחירה מרשימה).
2. החלפת התוכן של אותו חלון, עם כפתור חזרה.
3. עמוד מלא, אם התהליך ארוך.
4. במקום חלון אישור: ביצוע מיידי עם אפשרות `Undo`, כשהפעולה הפיכה.

</div>

```html
<!-- BEFORE: the button opens a second dialog on top of the first -->
<dialog id="new-event">
  <button onclick="addGuestsDialog.showModal()">Add guests</button>
</dialog>

<!-- AFTER: guests are added in place -->
<dialog id="new-event">
  <label for="guests">Guests</label>
  <input id="guests" list="people" autocomplete="off">
  <datalist id="people"><option value="Maya"><option value="Jonas"></datalist>
</dialog>
```

<div dir="rtl">

**חריג:** אישור לפני פעולה בלתי הפיכה. גם אז, עדיף להציג אותו בתוך החלון הפתוח.

### כלל 4: לכתוב פשוט

*Write plain copy*

**סימן לזיהוי:** כותרות שנשמעות כמו פרסומת בתוך המוצר עצמו, סימני קריאה, וכפתורים שלא אומרים מה יקרה.

**בדוגמה:** מסך ניהול קבצים. אלה ההחלפות:

| לפני | אחרי |
|---|---|
| `Your files, finally free` | `Files` |
| `Let's go!` | `Upload files` |
| `Room to breathe` | `Storage` |
| `Sleep well tonight` | `Backups` |
| `Better together, not apart` | `Shared folders` |
| `Goodbye, clutter!` | `Deleted files` |

**למה:** המשתמש סורק את המסך כדי למצוא דבר מסוים. סיסמה מאלצת אותו לתרגם אותה קודם לשם של הדבר.

**מה לעשות:** כותרת היא שם העצם שהמשתמש היה מחפש. כפתור הוא פועל ומושא: מה יקרה ולמה. אותו דבר נקרא באותו שם בכל המסכים.

</div>

```html
<!-- BEFORE -->
<h1>Your files, finally free</h1> <button>Let's go!</button>

<!-- AFTER -->
<h1>Files</h1> <button>Upload files</button>
```

<div dir="rtl">

**בעברית:** "הקבצים שלי" ולא "כל מה שחשוב לך, במקום אחד". "שמירת משמרת" ולא "יאללה, מתחילים!".

**חריג:** דף שיווקי. גם שם, הכפתור צריך לומר מה יקרה.

### כלל 5: לבקר, ואז למחוק עוד

*Critique it, then delete more*

**סימן לזיהוי:** הגרסה הראשונה כוללת ברכה, כרטיסי סטטיסטיקה, שורת פילטרים ומטא־דאטה בכל שורה, ואיש לא ביקש אותם.

**בדוגמה:** מסך הזמנות של בקתות נופש. נמחקו `Welcome back, Sam`, שלושה כרטיסי נתונים (128 הזמנות, 94% תפוסה, דירוג 4.8), ארבעה פילטרים ושורת "הוזמן לפני 3 ימים" בכל רשומה. נשארו כותרת, כפתור הוספה, ולכל הזמנה שם, בקתה ותאריכים.

**למה:** מודל שפה נוטה להוסיף רכיבים שנפוצים במסכים דומים, גם כשאין להם תפקיד במסך הזה.

**מה לעשות:** אחרי הגרסה הראשונה, עבור אלמנט אלמנט וכתוב לעצמך איזו החלטה או פעולה הוא משרת. אין תשובה? מחק. חזור על הסבב עד שאין מה למחוק.

</div>

```text
Element          Serves which decision or action?     Verdict
Greeting         none                                 delete
Stat cards       nobody asked, no action follows      delete
Filters          only 4 rows in the list              delete
"Booked 3d ago"  does not affect hosting the guest    delete
Dates            who arrives when                     keep
```

<div dir="rtl">

**חריג:** זה הכלל שהכי קל להפריז בו. מנהל שעוקב אחרי תפוסה צריך את הנתון, ורשימה של מאות רשומות צריכה סינון. קבע לפי המשימה מסעיף 1 בסדר העבודה, ובמוצר קיים שאל לפני הסרה.

### כלל 6: תגיות רק לחריגים

*Badges are for exceptions*

**סימן לזיהוי:** תגית צבעונית בכל שורה, כולל שורות שבהן הכול תקין.

**בדוגמה:** שישה משלוחים, לכל אחד תגית: `Delivered`, `On time` או `Delayed`. בתיקון נשארה רק `Delayed` האדומה. המידע על השאר לא אבד, כי בשורת המשנה כבר כתוב `Delivered Dec 18` או `Arrives Dec 23`.

**למה:** הדגשה עובדת רק בניגוד לסביבה. כשהכול מודגש, האיחור נבלע.

**מה לעשות:** הגדר מהו המצב הרגיל והצג אותו כטקסט רגיל. תגית מופיעה רק כשנדרשת תשומת לב.

</div>

```jsx
// BEFORE
<Badge tone={toneFor(shipment.status)}>{shipment.status}</Badge>

// AFTER
<p className="secondary">{shipment.summary}</p>  {/* "Arrives Dec 23" */}
{shipment.status === "delayed" && <Badge tone="danger">Delayed</Badge>}
```

<div dir="rtl">

**חריג:** מסך שכל מטרתו השוואת סטטוסים. גם שם, תן צבע חזק רק לחריג. לפני שמסירים תגית, ודא שהמידע מופיע במקום אחר.

### כלל 7: התוכן לא קופץ

*No layout shift*

**סימן לזיהוי:** תמונה, מודעה או נתון נטענים באיחור ודוחפים את מה שמתחתיהם.

**בדוגמה:** עמוד חדר במלון. בלי תמונה, הכפתור `Book room` נמצא גבוה. כשהתמונה נטענת, הכול יורד, והכפתור כבר לא במקום שבו המשתמש עמד ללחוץ. בתיקון יש מלבן אפור בגודל התמונה כבר מהרגע הראשון, ושום דבר לא זז.

**למה:** המשתמש לוחץ על מה שהיה שם לפני רגע, ומגיע לדבר הלא נכון.

**מה לעשות:** שמור מקום מראש לכל דבר שנטען מאוחר: תמונות, גרפים, הודעות, מודעות. הגדר גם רוחב קבוע לכפתור שהטקסט שלו מתחלף ל־`Saving...`.

</div>

```html
<!-- BEFORE: height is unknown until the file arrives -->
<img src="room.jpg" alt="Double room with sea view">

<!-- AFTER: the browser reserves the space from width/height -->
<img src="room.jpg" alt="Double room with sea view" width="1200" height="450"
     style="width:100%; height:auto; background:#e8e8e6">
```

<div dir="rtl">

**חריג:** תוכן שנפתח בעקבות לחיצה של המשתמש, כמו אקורדיון. שם התזוזה צפויה.

### כלל 8: כל השורה לחיצה

*Make the full row clickable*

**סימן לזיהוי:** רשימה שבה רק קישור קטן בקצה (`View`, "פרטים") פותח את הפריט.

**בדוגמה:** רשימת מטופלים עם קישור `View` בכל שורה. בתיקון כל השורה היא קישור, בקצה יש חץ קטן, והשורה מקבלת רקע אפור במעבר עכבר.

**למה:** שטח לחיצה גדול קל יותר לפגיעה, בעיקר בטלפון. המילה `View` שחוזרת בכל שורה היא גם רעש.

**מה לעשות:** עטוף את השורה בקישור אמיתי, לא ב־`div` עם `onclick`, כדי שמקלדת, קורא מסך ופתיחה בלשונית חדשה יעבדו. הוסף מצבי `hover` ו־`focus-visible`.

</div>

```html
<!-- BEFORE -->
<li>Felix Brandt <a href="/patients/felix">View</a></li>

<!-- AFTER -->
<li><a class="row" href="/patients/felix">
  <span>Felix Brandt<small>Next visit Jan 7</small></span>
  <span class="chevron" aria-hidden="true"></span>
</a></li>
<style>
  .row { display:flex; justify-content:space-between; align-items:center;
         padding:12px; border-radius:8px; color:inherit; text-decoration:none; }
  .row small { display:block; }
  .row:hover { background:#efefed; }
  .row:focus-visible { outline:2px solid currentColor; }
  .chevron::after { content:"\203A"; }  /* the browser mirrors this arrow in RTL */
</style>
```

<div dir="rtl">

**חריג:** שורה עם כמה פעולות שונות. אל תשים כפתור בתוך קישור: השאר את שם הפריט כקישור הראשי ואת הכפתורים לידו.

### כלל 9: ללמוד מאפליקציות אמיתיות

*Study real apps*

**סימן לזיהוי:** סידור המסך הומצא מאפס, ורכיבים שקשורים זה לזה רחוקים זה מזה.

**בדוגמה:** עמוד תשלום עם `Total $64.00` למעלה וכפתור `Place order` למטה. הסרטון מציג שלושה מסכים של אפליקציות, ובשלושתם שורת הסכום צמודה לכפתור. בתיקון הסכום עבר אל מעל הכפתור.

**למה:** למסכים נפוצים כמו תשלום, התחברות, חיפוש והגדרות כבר יש מבנה שהמשתמשים מכירים. סטייה ממנו דורשת סיבה.

**מה לעשות:**

1. בקש מהמשתמש צילומים של שניים או שלושה מוצרים מוכרים עם אותו סוג מסך, או חפש אותם אם יש לך גישה לרשת.
2. רשום מה משותף לכולם: סדר, קרבה בין רכיבים, מיקום הפעולה הראשית.
3. אמץ את המבנה המשותף. אל תעתיק מיתוג, צבעים, טקסטים או איורים.
4. אם לא בדקת מקור אמיתי, אמור זאת. אל תכתוב "כמו ב־X" מהזיכרון.

</div>

```html
<!-- BEFORE: total at the top, far from the action -->
<h1>Checkout</h1> <p>Total $64.00</p> <form>...</form> <button>Place order</button>

<!-- AFTER: total sits right above the button it explains -->
<h1>Checkout</h1> <form>...</form> <p>Total $64.00</p> <button>Place order</button>
```

<div dir="rtl">

**חריג:** מסך ייחודי למוצר שאין לו מקבילה. שם מתחילים מהמשימה של המשתמש.

### כלל 10: שלד טעינה אחד

*Use one skeleton*

**סימן לזיהוי:** בזמן טעינה מתחלפים כמה מצבי ביניים, או שהשלד האפור לא דומה לתוכן שמגיע.

**בדוגמה:** מסך הודעות שמציג ארבעה ריבועים גדולים, אחר כך `No messages yet`, אחר כך פסים אפורים, ורק אז את ההודעות. בתיקון יש שלד אחד בצורת התוכן: עיגול לתמונה, שני פסים לשם ולהודעה, פס קצר לשעה.

**למה:** כל החלפה נראית כמו תקלה. `No messages yet` לפני שהטעינה הסתיימה הוא גם מידע שגוי.

**מה לעשות:** שלד אחד לכל המסך, באותם מידות וריווח של התוכן הסופי. הצג מצב ריק רק אחרי שהטעינה הסתיימה והרשימה באמת ריקה.

</div>

```jsx
// BEFORE: the empty state flashes while data is still loading
if (messages.length === 0) return <p>No messages yet</p>;

// AFTER: one state at a time, in this order
if (isLoading) return <MessagesSkeleton rows={5} />;  // same layout as a real row
if (error) return <LoadError onRetry={reload} />;
if (messages.length === 0) return <p>No messages yet</p>;
return <MessageList items={messages} />;
```

<div dir="rtl">

**חריג:** טעינה קצרה מאוד. שלד שמהבהב לרגע גרוע ממסך שלא השתנה, ולכן אפשר להשהות מעט את הצגתו.

## רשימת בדיקה לפני מסירה

- [ ] אין פס צבע דקורטיבי בצד כרטיסים או שורות.
- [ ] אין טקסט עזר שחוזר על התווית שלו.
- [ ] אף חלון לא נפתח מתוך חלון אחר.
- [ ] כל כותרת היא שם הדבר, וכל כפתור אומר מה יקרה.
- [ ] לכל אלמנט יש החלטה או פעולה שהוא משרת.
- [ ] תגיות מופיעות רק על חריגים.
- [ ] שום דבר לא זז כשתמונות או נתונים נטענים.
- [ ] שורה ברשימה לחיצה כולה, עובדת גם במקלדת.
- [ ] מבנה המסך נבדק מול מוצרים אמיתיים, או שנאמר במפורש שלא נבדק.
- [ ] יש שלד טעינה אחד, בצורת התוכן, ומצב ריק מופיע רק אחרי הטעינה.
- [ ] שגיאות, אזהרות, מחירים, תוויות ונגישות לא נמחקו.

## חיפוש מהיר בקוד קיים

הפקודות מאתרות חשודים בלבד. בדוק כל ממצא לפני שינוי.

</div>

```bash
# Rule 1: decorative side borders (CSS and Tailwind)
rg -n "border-(left|right|inline-start):|border-[lrs]-(2|4|8)" src

# Rule 3: dialog count per file, inspect files with more than one
rg --count-matches "<(dialog|Dialog|Modal)\b" src

# Rule 6: every place a badge is rendered
rg -n "<(Badge|Chip|Tag)\b" src

# Rule 7: images, check each one for reserved space
rg -n "<img\b" src

# Rule 8: small "view" links and clickable divs
rg -n ">(View|Details|פרטים|צפייה)<|<div[^>]*onClick" src
```

<div dir="rtl">

## גרסה קצרה להדבקה בהוראות קבועות

</div>

```text
UI rules: every element must serve a user decision or action, otherwise delete it.
1. No decorative colored side borders.
2. No helper text that repeats its label.
3. Never open a modal from a modal.
4. Titles name the thing. Buttons say what happens.
5. After the first draft, critique it and delete more.
6. Badges only for exceptions.
7. Reserve space for anything that loads late.
8. The whole list row is a real link.
9. Check layout against real apps. Never claim a reference you did not check.
10. One loading skeleton, shaped like the content. Empty state only after loading ends.
Never remove errors, warnings, prices, legal text, labels or accessibility.
In an existing product, ask before removing a working feature.
```

<div dir="rtl">

## מקור ורמת ודאות

- עשרת הכללים והדוגמאות: הסרטון *How to unslop your UI, part 1* של @gkurttech ב־X, מ־24 בדצמבר 2026. בתגובות, @gwevans6 טוען שהם חופפים לטיפים שפרסם יומיים קודם.
- בסרטון מופיעים רק כותרת, לפני ואחרי. ההסברים, הקוד, החריגים, הגבולות ופקודות החיפוש נוספו על ידי Claude. פסקול הסרטון לא נבדק.
- אלה כללי אצבע של מעצב, לא ממצאי מחקר. כללים 3, 7 ו־8 הם עקרונות שימושיות ותיקים. כלל 1 הוא בעיקר טעם ואופנה.

</div>
