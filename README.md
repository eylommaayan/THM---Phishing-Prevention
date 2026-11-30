# THM---Phishing-Prevention
חדר זה מעביר אותנו מצד החקירה והתגובה אל צד ההגנה הארגונית והמניעה הפרואקטיבית. במדריך זה אנו מפרקים ומיישמים את שכבות ההגנה המרכזיות שנועדו לבלום הודעות פישינג לפני שהן מגיעות לתיבת הדואר של המשתמש, החל מאימות והצפנה ברמת ה-DNS והדואל (SPF, DKIM, DMARC, S/MIME) ועד לניתוח תעבורת רשת של פרוטוקול SMTP באמצעות Wireshark.




<img width="1917" height="531" alt="image" src="https://github.com/user-attachments/assets/5e1a1e6a-f254-4341-b792-1e1520361567" />


# מדריך לימודי מלא: הגנה ומניעת פישינג (Phishing Prevention) - TryHackMe Walkthrough

## סקירת החדר

חדר זה מעביר אותנו מצד החקירה והתגובה אל צד ההגנה הארגונית והמניעה הפרואקטיבית. במדריך זה אנו מפרקים ומיישמים את שכבות ההגנה המרכזיות שנועדו לבלום הודעות פישינג לפני שהן מגיעות לתיבת הדואר של המשתמש, החל מאימות והצפנה ברמת ה-DNS והדואל (SPF, DKIM, DMARC, S/MIME) ועד לניתוח תעבורת רשת של פרוטוקול SMTP באמצעות Wireshark.

---

## משימה 1: Introduction (מבוא להגנה מפני פישינג)

מתקפות פישינג נותרות אחת הדרכים הנפוצות והיעילות ביותר עבור תוקפים להשיג גישה ראשונית (Initial Access) למערכות הארגון. מסגרת ה-MITRE ATT&CK מגדירה טכניקות אלו (כגון Phishing for Information) כניסיון להערים על משתמשים כדי שיחשפו מידע רגיש או יפעילו קוד זדוני. כדי להתמודד עם האיום, צוותי הגנה פורסים בקרות טכנולוגיות שנועדו לזהות, לסנן ולחסום הודעות זדוניות בשכבת השרת והרשת.

### מה אנו לומדים במשימה זו:

* תפקידן של בקרות אבטחת הדואל בבלימת מתקפות פישינג בשלב הגישה הראשונית (Initial Access).
* הכרת מפת הדרכים של פרוטוקולי האימות וההצפנה (SPF, DKIM, DMARC, S/MIME) המגינים על תשתית הדואל הארגונית.
* הבנת חשיבות הניטור של תעבורת SMTP ברמת הרשת ככלי לזיהוי חסימות ואיומים.

### מה אנו עושים במשימה זו:

* מצטרפים לחדר המעבדה, סוקרים את מטרות הלמידה ומאשרים את התחלת התרגול.

### שאלות ותשובות:

* שאלה: I understand the learning objectives and am ready to learn about phishing prevention!
* תשובה: לוחצים על כפתור השלמת המשימה (Task Completed).

---

## משימה 2: Sender Policy Framework - SPF (מסגרת מדיניות שולחים)

מנגנון SPF משמש לאימות זהות השרת השולח. באמצעות פרסום רשומת טקסט (DNS TXT) בדומיין הארגוני, בעל הדומיין מצהיר אילו כתובות IP ושרתי דואר חיצוניים מורשים לשלוח הודעות דואל מטעמו. כאשר שרת מקבל הודעה נכנסת, הוא בודק את רשומת ה-SPF של הדומיין השולח ופועל בהתאם לתוצאת האימות:

| תוצאת אימות (Verification Result) | פעולה מיועדת (Intended Action) | משמעות אופרטיבית |
| --- | --- | --- |
| Pass, Neutral, None | Accept | קבלת ההודעה ועיבודה כרגיל אל תיבת הנמען |
| SoftFail, PermError | Flag | סימון ההודעה כחשודה (לרוב העברה לספאם) אך מתן אפשרות למסירתה |
| Fail, TempError | Reject | דחיית ההודעה ומחיקתה באופן מיידי ברמת השרת |

מבנה רשומת SPF לדוגמה:
`v=spf1 ip4:127.0.0.1 include:_spf.google.com -all`

* `v=spf1` — מציין את תחילת הרשומה וגרסת הפרוטוקול.
* `ip4:127.0.0.1` — מגדיר כתובת IPv4 ספציפית המורשית לשלוח דואל.
* `include:_spf.google.com` — מאשר לכל שרתי הדואר המורשים של דומיין חיצוני לשלוח בשמנו.
* `-all` — מדיניות Hard Fail הקובעת שכל שרת שאינו מופיע ברשימה יידחה לחלוטין.

### מה אנו לומדים במשימה זו:

* כיצד מנגנון SPF מונע זיוף כתובות שולח (Email Spoofing) על ידי אימות כתובת ה-IP של השרת השולח מול רשומות ה-DNS.
* כיצד לפענח תחביר של רשומת SPF ולהבחין בין מנגנוני הכללה (include) למדיניות דחייה (-all לעומת ~all).
* מהי המשמעות המעשית של תוצאות האימות השונות על מסירת ההודעה.

### מה אנו עושים במשימה זו:

* מנתחים את רשומת ה-SPF של TryHackMe באמצעות הכלי SPF Surveyor (מבית dmarcian) ומונים את הדומיינים המורשים לשלוח דואל מטעמה (`_spf.google.com`, `email.chargebee.com`, `7168674.spf05.hubspotemail.net`).
* בודקים בטבלת הפעולות מהי הפעולה המיועדת כאשר מתקבלת תוצאת SoftFail.

### שאלות ותשובות:

* שאלה 1: Based on TryHackMe's SPF record above, how many domains are authorized to send email on its behalf?
* תשובה: 3
* שאלה 2: What is the intended action of an email that returns a SoftFail verification result?
* תשובה: Flag

---

## משימה 3: DomainKeys Identified Mail - DKIM (דואל מזוהה מפתחות דומיין)

מנגנון DKIM מוסיף שכבת אימות קריפטוגרפית המבטיחה הן את אותנטיות השולח והן את שלמות ההודעה (Data Integrity). שרת הדואר השולח חותם דיגיטלית על כותרי ההודעה וגוף ההודעה באמצעות מפתח פרטי (Private Key), ואילו השרת המקבל שולף את המפתח הציבורי (Public Key) מתוך רשומת DKIM ב-DNS של הדומיין השולח כדי לאמת את החתימה. היתרון המרכזי של DKIM על פני SPF הוא שרידותו בעת העברת הודעות הלאה (Email Forwarding), שכן החתימה נשמרת גם כאשר שרת ביניים מעביר את ההודעה.

מבנה רשומת DKIM לדוגמה:
`v=DKIM1; k=rsa; p=<public_key>`

* `v=DKIM1` — מציין את גרסת תקן ה-DKIM.
* `k=rsa` — מגדיר את אלגוריתם ההצפנה (RSA).
* `p=` — מכיל את המפתח הציבורי המשמש לאימות החתימה הדיגיטלית.

### מה אנו לומדים במשימה זו:

* כיצד קריפטוגרפיה א-סימטרית (מפתח פרטי לחתימה ומפתח ציבורי ב-DNS לאימות) מגינה מפני שינוי תוכן ההודעה בדרך.
* מדוע DKIM פותר את מגבלת השרידות של SPF בעת העברת הודעות בין שרתים.
* כיצד לאתר ולפענח שגיאות אימות DKIM (כגון permerror) בתוך כותר `Authentication-Results`.

### מה אנו עושים במשימה זו:

* סוקרים את צילום המסך של כותר דואל החשוד כספאם תחת שורת `Authentication-Results` ומאתרים את הסיבה לשגיאת `dkim=permerror` המופיעה בסוגריים.



### שאלות ותשובות:

* שאלה 1: Based on the sample header above, what is the reason for the permerror?
* תשובה: no key for signature



---

## משימה 4: Domain-Based Message Authentication, Reporting, and Conformance - DMARC

פרוטוקול DMARC מאחד את תוצאות הבדיקה של SPF ו-DKIM באמצעות עיקרון הנקרא יישור קו (Alignment). הוא מוודא שהדומיין המופיע בשורת השולח הגלויה למשתמש (Header From) תואם לדומיין שאומת בפועל על ידי SPF או DKIM. בנוסף, DMARC מגדיר מדיניות ברורה לשרת המקבל כיצד לנהוג בהודעות שנכשלו באימות, ומספק מנגנון דיווח מצטבר (rua) לבעל הדומיין.

מבנה רשומת DMARC לדוגמה:
`v=DMARC1; p=quarantine; rua=mailto:postmaster@website.com`

* `v=DMARC1` — תג חובה המציין את גרסת התקן.
* `p=` — מגדיר את מדיניות האכיפה: `none` (ניטור בלבד ללא חסימה), `quarantine` (העברה לתיקיית הספאם), או `reject` (דחייה וחסימה מוחלטת של ההודעה).
* `rua=` — כתובת דואל לקבלת דו"חות ניטור תקופתיים על תעבורת הדומיין.

### מה אנו לומדים במשימה זו:

* כיצד מנגנון ה-Alignment של DMARC מונע מתוקפים לזייף את כתובת השולח הגלויה גם אם עברו בדיקת SPF/DKIM על דומיין אחר.
* ההבדלים ברמת האבטחה בין שלוש רמות המדיניות (`none`, `quarantine`, `reject`).
* כיצד לבדוק תקינות רשומות אבטחת דואל של ארגונים באמצעות כלי Domain Checker.

### מה אנו עושים במשימה זו:

* בוחנים את רשומת ה-DMARC של microsoft.com ומזהים איזו מדיניות מספקת את ההגנה המרבית על ידי חסימה מוחלטת של הודעות שנכשלו באימות.

### שאלות ותשובות:

* שאלה 1: Which DMARC policy provides the greatest amount of protection by blocking emails that fail the DMARC check?
* תשובה: p=reject

---

## משימה 5: Secure/Multipurpose Internet Mail Extensions - S/MIME

תקן S/MIME מספק אבטחה מקצה לקצה עבור הודעות דואל באמצעות קריפטוגרפיה א-סימטרית ותעודות דיגיטליות, והוא מורכב משני מנגנונים מרכזיים:

1. חתימה דיגיטלית (Digital Signature) — השולח חותם על ההודעה במפתח הפרטי שלו, והנמען מאמת באמצעות המפתח הציבורי של השולח. מנגנון זה מבטיח אימות זהות (Authentication), אי-התכחשות (Non-repudiation) ושלמות מידע (Data Integrity).
2. הצפנה (Encryption) — השולח מצפין את תוכן ההודעה באמצעות המפתח הציבורי של הנמען, כך שרק הנמען המחזיק במפתח הפרטי התואם יוכל לפענח ולקרוא אותה. מנגנון זה מבטיח סודיות (Confidentiality).

### מה אנו לומדים במשימה זו:

* ההבדל המהותי בין חתימה דיגיטלית (המגינה על זהות השולח ושלמות התוכן) לבין הצפנה (המגינה על סודיות התוכן מפני ציתות).
* תהליך החלפת המפתחות והתעודות הדיגיטליות בין שולח לנמען בעת התכתבות מאובטחת.

### מה אנו עושים במשימה זו:

* סוקרים את תכונות האבטחה של תקן S/MIME ומזהים איזה רכיב מבטיח שרק הנמען המיועד יוכל לקרוא את תוכן ההודעה.

### שאלות ותשובות:

* שאלה 1: Which S/MIME component ensures that only the intended recipient can read the contents of an email message?
* תשובה: Encryption

---

## משימה 6: Analyzing SMTP Responses (ניתוח תגובות SMTP בתעבורת רשת)

מהו פרוטוקול SMTP ומדוע אנו מנתחים אותו?
פרוטוקול SMTP (Simple Mail Transfer Protocol) הוא פרוטוקול התקשורת הסטנדרטי להעברה ושליחה של הודעות דואל ברשת האינטרנט בין שרתי דואר. אנו מנתחים תעבורת SMTP ברמת הרשת מכיוון שכל מסירת הודעה מתנהלת כשיחה של פקודות ותגובות בין השרת השולח לשרת המקבל. כאשר שרת דואר ארגוני בודק הודעה נכנסת מול מסנני ספאם, רשימות חסימה ומנגנוני אימות, הוא מחזיר קוד סטטוס תלת-ספרתי המתעד את החלטתו:

* סדרת 2xx — הצלחה (לדוגמה: `220 Service ready`).
* סדרת 4xx — כשל זמני (Temporary failure), כגון שגיאת חיבור `421`.
* סדרת 5xx — כשל קבוע (Permanent failure), המעיד על דחייה וחסימה מוחלטת של ספאם או תוכן מסוכן (כגון קודים `552`, `553`, `554`).

ניתוח קודי תגובה אלו בלכידת תעבורה (PCAP) מאפשר לנו לראות בזמן אמת אילו הודעות נבלמו על ידי מערכות ההגנה ומדוע.

### מה אנו לומדים במשימה זו:

* תפקידו של פרוטוקול SMTP כשכבת התובלה של הדואל ומשמעות קודי התגובה (2xx, 4xx, 5xx) בזיהוי חסימות.
* שימוש במסנני תצוגה (Display Filters) ב-Wireshark לסינון תעבורה לפי קודי תגובה (`smtp.response.code`) או חיפוש מחרוזות תוכן (`frame contains`).
* פענוח פרטי תגובת השרת בעץ הפרוטוקול לזיהוי חסימות מרשימות שחורות (כגון Spamhaus) וחסימות אבטחה.

### מה אנו עושים במשימה זו (תדריך שלב אחר שלב):

1. מפעילים את מכונת המעבדה ופותחים את הקובץ `traffic.pcap` משולחן העבודה בתוכנת Wireshark.
2. מקלידים בשורת המסנן את השדה `smtp.response.code` כדי להציג את כל תגובות השרת המכילות קוד סטטוס.
3. מסננים לפי קוד 220 באמצעות `smtp.response.code == 220` ובודקים בשורת המצב בתחתית החלון (Displayed) כמה חבילות תואמות קיימות (19).
4. מאתרים הודעה שנחסמה על ידי Spamhaus באמצעות המסנן `frame contains "spamhaus"`, בוחרים בחבילה היחידה שנמצאה (חבילה 156), ומזהים את קוד התגובה בעמודת Info מיד לאחר `S:` (553).
5. מרחיבים בחלונית פרטי החבילה את `Simple Mail Transfer Protocol` ואז את `Response`, ומעתיקים את תיאור קוד התגובה המלא המופיע לאחר `Response code:`.
6. מסננים לפי קוד 552 באמצעות `smtp.response.code == 552` וקוראים בשורת המצב למטה כמה הודעות נחסמו על ידי שרתי גוגל עקב הצגת סיכון אבטחה פוטנציאלי (6).

### שאלות ותשובות:

* שאלה 1: Which Wireshark filter can you use to narrow down your results based on SMTP response codes?
* תשובה: smtp.response.code
<img width="1785" height="301" alt="image" src="https://github.com/user-attachments/assets/b8a7da05-db0d-42cb-8994-84dcd73fe194" />

* שאלה 2: How many packets in the capture contain the SMTP response code 220 Service ready?
* תשובה: 19
*
*<img width="1856" height="365" alt="image" src="https://github.com/user-attachments/assets/76fed9a2-9b2a-42c8-b3e0-9c5527e7ffd1" />

*כדי להגיע לתשובה, הרצנו ב-Wireshark את המסנן `frame contains "spamhaus"` ואיתרנו את החבילה הבודדת שנחסמה על ידי רשימת החסימה (חבילה מספר 156). מתוך עמודת ה-Info ופירוט השכבה של פרוטוקול ה-SMTP בחלונית פרטי החבילה (תחת השדה Response), זיהינו שקוד התגובה שהשרת החזיר הוא **553**, ומתחתיו בשורת ה-Response code חילצנו את הודעת הדחייה המלאה: **Requested action not taken: mailbox name not allowed (553)**.

<img width="1750" height="443" alt="image" src="https://github.com/user-attachments/assets/70e5bedb-6bb1-4a98-9f7d-2b69999d24c3" />

* שאלה 3: One SMTP response indicates that an email was blocked by spamhaus.org. What response code did the server return?
*תשובה: 553

* שאלה 4: Based on the packet from the previous question, what is the full Response code: message?
* תשובה:
*
<img width="1858" height="246" alt="image" src="https://github.com/user-attachments/assets/483f6c50-7f77-4798-b135-40195761af5c" />

* Requested action not taken: mailbox name not allowed (553)
* שאלה 5: Sear
*<img width="1800" height="259" alt="image" src="https://github.com/user-attachments/assets/13a246dd-4dde-42f2-a8d8-fe5465691ef6" />

* ch for response code 552. How many messages were blocked for presenting potential security issues?
* תשובה:
*
* 6
![Uploading image.png…]()
