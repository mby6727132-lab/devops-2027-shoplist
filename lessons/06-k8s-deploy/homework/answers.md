# שיעור 6 — תשובות

## 1. שמות ה-images ו-imagePullPolicy
השמות ש-Compose נותן (docker-backend) נקבעים אוטומטית לפי שם התיקייה, ויכולים להשתנות. ב-Kubernetes ה-Deployment מחפש image לפי שם מדויק, ולכן נתנו שם קבוע משלנו: shoplist-backend:local.
בלי imagePullPolicy: Never, ‏Kubernetes היה מנסה להוריד את ה-image מ-registry באינטרנט (Docker Hub), לא היה מוצא אותו, וה-pod היה נתקע ב-ErrImagePull או ב-ImagePullBackOff.

## 2. פענוח הסיסמה מה-Secret
הרצתי ב-PowerShell:
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("c2hvcHBhc3M="))
והתקבל shoppass.
זה אומר ש-Secret לא מוצפן: base64 הוא רק קידוד, וכל מי שיכול לקרוא את ה-Secret מפענח אותו בפקודה אחת. ההגנה האמיתית היא הרשאות (RBAC), הצפנה של etcd, ולא לשמור סיסמאות אמיתיות ב-Git.

## 3. למה המוצרים נשארו
הקובץ postgres-pvc.yml: ה-PVC שומר את הנתונים מחוץ ל-pod. ה-pod החדש התחבר לאותו PVC, דרך volumes ו-volumeMounts ב-postgres-deployment.yml, ומצא את המוצרים.
הפקודה שכן הייתה מוחקת אותם: kubectl delete pvc postgres-pvc -n shoplist.

## 4. בלי depends_on
אם ה-backend עולה לפני postgres, הוא לא מצליח להתחבר, ה-readinessProbe שלו נכשל, וה-pod נשאר 0/1. ‏Kubernetes ממשיך לבדוק עד ש-postgres מוכן, ואז הבדיקה מצליחה.
ה-readinessProbe דואג שהוא לא יקבל בקשות: כל עוד הבדיקה נכשלת, ה-pod לא נכנס ל-endpoints, וה-Service לא שולח אליו בקשות.

## 5. ד8: מדבקה שגויה ב-Service
בדפדפן הנורית של backend הפכה לאדומה, והמוצרים לא נטענו. ה-pods של backend לא נפלו: הם המשיכו לרוץ ב-1/1 Running.
ב-kubectl get endpoints backend לא הופיעו כתובות (<none>), כי ה-selector חיפש pods עם המדבקה app: backnd, ואין pod כזה. ה-Service קיים, אבל אין מאחוריו אף pod. אחרי התיקון ל-app: backend הכתובות חזרו, והנורית חזרה לירוק.

## 6. שינוי ב-app-config לא נכנס
משתני סביבה נקראים רק כשה-pod עולה. שינוי ב-ConfigMap לא משנה pods שכבר רצים.
הפתרון: להפעיל מחדש את ה-pods, עם kubectl rollout restart deployment/backend -n shoplist.

## 7. כמה פעמים כתוב shoplist
השורה namespace: shoplist מופיעה פעם אחת בכל קובץ, ובקובץ namespace.yml כתוב name: shoplist. כלומר זה מופיע ב-13 קבצים (12 הקבצים ועוד app-config.yml).
כדי להריץ עותק ב-namespace בשם shoplist-test צריך לשנות את כל 13 הקבצים, ידנית. זו הבעיה ש-Helm פותר: כותבים את הערך פעם אחת במקום אחד, והוא נכנס לכל הקבצים.