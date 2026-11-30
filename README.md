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
<img width="1868" height="696" alt="image" src="https://github.com/user-attachments/assets/fc18ece6-b071-4742-9452-f865d5bd56cb" />


משימה 7: Inspecting Emails and Attachments (בדיקת הודעות דואל וקבצים מצורפים)
קודי תגובה של SMTP מראים לנו כיצד השרתים טיפלו בהודעה, אך אינם חושפים את תוכנה הפנימי. מפענח ה-IMF (Internet Message Format) של Wireshark מרכיב מחדש את הודעות הדואל המועברות על גבי פרוטוקול SMTP, ומאפשר לנו לבחון אותן כקוד מקור גולמי של הודעה: שדות השולח והנמען, תוכנת הדואל שממנה נשלחו, סוג התוכן, וקבצים מצורפים יחד עם שיטת הקידוד שלהם.

מה אנו לומדים במשימה זו:
כיצד להרכיב ולנתח הודעות דואל שלמות מתוך תעבורת SMTP באמצעות מפענח ה-IMF (Internet Message Format) ב-Wireshark.

כיצד לאתר קבצים מצורפים בתוך מבנה MIME (כגון קובצי ZIP או קובצי שומר מסך .scr המשמשים להסוואת קובצי הרצה), לחלץ את שמם ולזהות את שיטת הקידוד שלהם (base64).

כיצד להפיק מידע תשתיתי ומודיעיני מתוך גוף ההודעות וכותרי ה-IMF, כגון תוכנת הדואל של השולח (X-Mailer) וכתובות IP המעורבות בהודעות שגיאה על אי-מסירה.

מה אנו עושים במשימה זו (תדריך שלב אחר שלב):
ממשיכים עם קובץ הלכידה traffic.pcap, מקלידים בשורת המסנן את הביטוי smtp בלבד כדי להציג הן את תגובות השרת והן את תעבורת הלקוח (כולל חבילות DATA fragment הנושאות את תוכן ההודעות), וקוראים בשורת המצב למטה את מספר החבילות המוצגות (512).

מבודדים את חבילה 270 באמצעות המסנן frame.number == 270 (או דרך התפריט Go -> Go to Packet / קיצור המקשים Ctrl+G).

גוללים בתוך מטען החבילה (Payload) בחלונית פרטי החבילה אל מקטע ה-MIME המוגדר כ-Content-Type: application/octet-stream, ומאתרים את שם הקובץ המצורף בפרמטר name= ובפרמטר filename= תחת כותר Content-Disposition (document.zip).

גוללים מעלה באותו מטען אל גוף הודעת השגיאה המדווחת כי ההודעה לא נמסרה בתוך 5 ימים, ומחלצים בשורה המתחילה במילה Host את כתובת ה-IP של השרת שאינו מגיב (212.253.25.152).

מסננים את התעבורה באמצעות המסנן imf contains "attachment.scr" כדי לקפוץ ישירות אל ההודעה המכילה את הקובץ המצורף החשוד (חבילה 685).

מרחיבים בחלונית פרטי החבילה את Internet Message Format ומאתרים תחת כותר X-Mailer את שם וגרסת תוכנת הדואל שממנה נשלחה ההודעה (Microsoft Outlook Express 6.00.2600.0000).

מרחיבים את MIME Multipart Media Encapsulation ואת המקטע הפנימי מסוג application/octet-stream, ובודקים בכותר Content-Transfer-Encoding את שיטת הקידוד של הקובץ (base64).

שאלות ותשובות:
שאלה 1: How many SMTP packets are available for analysis?

תשובה: 512
<img width="1888" height="815" alt="image" src="https://github.com/user-attachments/assets/d7d3179d-e6b4-4240-bc62-cad2da2ac765" />

שאלה 2: What is the name of the attachment in packet 270?

תשובה: document.zip
<img width="1862" height="393" alt="image" src="https://github.com/user-attachments/assets/48c62a3e-39c2-4019-9797-f3bda02ea91a" />

שאלה 3: According to the message in packet 270, which Host IP address is not responding, making the message undeliverable?

תשובה: 212.253.25.152
<img width="1894" height="677" alt="image" src="https://github.com/user-attachments/assets/fc9034a9-0e12-43e7-853e-69dc8a49b441" />

שאלה 4: By filtering for imf, which email client was used to send the message containing the attachment attachment.scr?

תשובה: Microsoft Outlook Express 6.00.2600.0000
![Uploading image.png…]()

שאלה 5: Which type of encoding is used for this potentially malicious attachment?

תשובה: base64

## משימה 8: How Organizations Stop Phishing (כיצד ארגונים בולמים מתקפות פישינג)

מעבר למנגנוני האימות הבסיסיים (SPF, DKIM, DMARC), ארגונים מודרניים פורסים שכבות הגנה מתקדמות המשלבות בקרות טכנולוגיות אוטומטיות יחד עם כלים והדרכות עבור המשתמשים בקצה:

הגנות טכנולוגיות (Technical Defenses):

* סינון דואל (Email Filtering) — סינון המבוסס על מוניטין של כתובות IP ודומיינים, המאפשר חסימה או בידוד (Quarantine) של הודעות חשודות.
* שערי דואל מאובטחים (Secure Email Gateways - SEGs) — מערכות הסורקות לעומק הודעות נכנסות כדי לזהות ניסיונות התחזות, זיוף כתובות וטכניקות פישינג מתקדמות שמסננים רגילים עלולים להחמיץ.
* שכתוב קישורים (Link Rewriting) — החלפת כתובות URL חשודות או לא מוכרות בקישורים מנותבים מחדש ובטוחים, המאפשרים למערכת לסרוק ולאמת את יעד הקישור בזמן אמת בעת הלחיצה.
* ארגז חול (Sandboxing) — בידוד והרצה של קישורים או קבצים מצורפים חשודים בתוך סביבה וירטואלית מנותקת ומאובטחת, כדי לצפות בהתנהגותם ולזהות פעילות זדונית מבלי לסכן את מערכות הארגון האמיתיות.

כלים והדרכות למשתמשים (User-Facing Tools & Training):

* מחווני אמון ואזהרה (Trust and Warning Indicators) — הצגת באנרים ויזואליים בתיבת הדואר (כגון External Sender או Suspicious Link) המסייעים למשתמש להבחין בין שולח מהימן לגורם חיצוני או חשוד.
* דיווח על פישינג (Phishing Reporting) — כפתור ייעודי ופשוט בתוך ממשק הדואל המאפשר למשתמשים לדווח מיידית לצוות האבטחה על הודעות חשודות.
* הדרכות מודעות (User Awareness Training) — הכשרת עובדים לזיהוי ניסיונות פישינג, טקטיקות הנדסה חברתית והרגלי עבודה בטוחים.
* תרגילי סימולציית פישינג (Phishing Simulation Exercises) — הרצת קמפיינים מבוקרים של פישינג מדומה כדי לבחון ולחזק את ערנות העובדים.

### מה אנו לומדים במשימה זו:

* השילוב ההכרחי בין הגנה טכנולוגית רב-שכבתית (Defense in Depth) לבין הגורם האנושי בבלימת מתקפות פישינג.
* תפקידו של מנגנון Sandboxing בניתוח התנהגותי בטוח של קבצים מצורפים וקישורים חשודים בסביבה מבודדת.
* כיצד כלי התראה, דיווח מהיר וסימולציות מצמצמים את סיכויי ההצלחה של הודעות פישינג שהצליחו לעקוף את מסנני השרת.

### מה אנו עושים במשימה זו:

* סוקרים את מערך הבקרות הטכנולוגיות והאנושיות המשמשות ארגונים להגנה מפני פישינג.
* מזהים מתוך רשימת הפתרונות את הטכניקה המאפשרת להריץ ולנתח קבצים מצורפים חשודים בסביבה וירטואלית מבודדת ללא סיכון להדבקת מערכות הייצור.
* מזינים את התשובה בשדה השאלה (`Sandboxing`).

### שאלות ותשובות:

* שאלה: A security team wants to implement a control to detect hidden malware inside email attachments. They need a way to analyze suspicious files without risking infection on real systems. Which protective technique would allow them to observe a file's behavior safely?
* תשובה: Sandboxing

---


משימה 9: Conclusion (סיכום החדר והמשך הלמידה)
בחדר זה חקרנו כיצד טכנולוגיות אימות והצפנה כגון SPF, DKIM, DMARC ו-S/MIME פועלות יחד כדי לאמת הודעות דואל ולהגן על משתמשים מפני מתקפות פישינג. לאחר מכן למדנו כיצד לפענח קודי תגובה של פרוטוקול SMTP ולנתח תעבורת רשת ורכיבי הודעות פנימיים (IMF) ב-Wireshark כדי להבין כיצד שרתי דואר מטפלים בהודעות נכנסות וחוסמים איומים. לבסוף, בחנו את הכלים והטכנולוגיות שארגונים פורסים לזיהוי ומניעת פישינג (כגון SEGs, שכתוב קישורים ו-Sandboxing), בשילוב מנגנוני מודעות ודיווח למשתמשים.

המשך הרחבת הידע בתחום חקירת פישינג ב-TryHackMe:

חדר Phishing Emails in Action — להתנסות מעשית בחקירת הודעות דואל חשודות.

חדר Phishing Analysis Tools — לסקירה מעמיקה של הכלים המשמשים אנליסטים לחקירת דואל.

מה אנו לומדים במשימה זו:
ראייה מערכתית של שרשרת ההגנה מפני פישינג: שילוב של אימות קריפטוגרפי ו-DNS, ניטור תעבורת SMTP, סינון מתקדם ומודעות משתמשים.

כיווני ההמשך המומלצים להעמקה בחקירת הודעות פישינג וכלי אנליזה במסלול SOC Level 1.

מה אנו עושים במשימה זו:
מסכמים את כלל המיומנויות והמושגים שנלמדו לאורך החדר.

מסמנים את השלמת המשימה האחרונה כדי לסיים את החדר בהצלחה.

שאלות ותשובות:
שאלה: Complete the room and continue on your cyber learning journey!

תשובה: לוחצים על כפתור השלמת המשימה (Task Completed).
