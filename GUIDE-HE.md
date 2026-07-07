   # מדריך ביצוע צעד-אחר-צעד — פרויקט סיכום DevOps

המדריך מוביל אותך מאפס ועד הגשה. בכל שלב שמסומן 📸 — צלם מסך למסמך הפרוטוקול.

---

## שלב 0: הכנות (חד-פעמי)

### 0.1 חשבון AWS ומפתחות גישה
1. היכנס ל-AWS Console → IAM → Users → צור משתמש `jenkins-deployer`.
2. הצמד הרשאה `AmazonEC2FullAccess`.
3. צור Access Key (סוג: Application running outside AWS) ושמור את שני הערכים. 📸

### 0.2 מפתח SSH במכונת Jenkins
```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
```
(אם Jenkins רץ כשירות ב-Windows — הרץ בתוך המשתמש שמריץ את Jenkins, או עדכן את הנתיבים ב-`terraform/variables.tf`.)

### 0.3 כלים במכונת Jenkins
ודא שמותקנים ונגישים ב-PATH: `terraform -version`, `ansible --version`, `git --version`, `curl --version`. 📸

> הערה: Ansible לא רץ על Windows באופן טבעי. בפרויקט הזה הפתרון: Jenkins controller רץ כשירות Windows (פורט 8082), וה-Job רץ על agent בתוך WSL Ubuntu-22.04 (label בשם `linux`) שבו מותקנים Terraform, Ansible ו-git. הפעלת ה-agent מחדש אחרי אתחול:
> ```
> wsl -d Ubuntu-22.04 -u root -- bash /mnt/c/devops/wsl-agent.sh
> ```

---

## שלב 1: ריפוזיטורי ב-GitHub

1. צור ריפו חדש בשם `devops-final-project` (Public).
2. מהתיקייה `devops-final-project` במחשב:
```bash
git init
git add .
git commit -m "DevOps final project: Jenkins + Terraform + Ansible"
git branch -M main
git remote add origin https://github.com/<USERNAME>/devops-final-project.git
git push -u origin main
```
3. ודא שב-GitHub רואים את כל הקבצים ואת ה-README. 📸

---

## שלב 2: הגדרת Credentials ב-Jenkins

1. Jenkins → Manage Jenkins → Credentials → Global → Add Credentials.
2. צור שניים מסוג **Secret text**:
   - ID: `aws-access-key-id` → הערך: ה-Access Key
   - ID: `aws-secret-access-key` → הערך: ה-Secret Key
3. 📸 את מסך רשימת ה-Credentials (הערכים מוסתרים אוטומטית).

---

## שלב 3: יצירת ה-Pipeline Job

1. New Item → שם: `deploy-website` → סוג: **Pipeline** → OK.
2. תחת Pipeline:
   - Definition: **Pipeline script from SCM**
   - SCM: Git, Repository URL של הריפו שלך, Branch: `*/main`
   - Script Path: `Jenkinsfile`
3. Save. 📸

---

## שלב 4: הרצת הפייפליין

1. לחץ **Build with Parameters** → `ACTION = apply` → Build.
2. עקוב ב-Console Output. שלבים צפויים:
   - Checkout ✓ → Terraform Init/Plan/Apply ✓ (כ-1-2 דקות)
   - Ansible ✓ (התקנת Nginx והעתקת האתר)
   - Validation ✓ — יודפס `SUCCESS: Website is accessible at http://<IP>`
3. 📸 את ה-Stage View הירוק ואת שורת ה-SUCCESS ב-Console.

---

## שלב 5: בדיקת האתר

1. פתח בדפדפן את הכתובת מה-Validation: `http://<IP>`.
2. האתר אמור להציג "האתר הוקם בהצלחה 🚀". 📸
3. אפשר גם לוודא ב-AWS Console → EC2 שהמכונה `devops-final-web` רצה. 📸

---

## שלב 6: דרישות ההגשה מההנחיות

### 6.1 משתמש עם הרשאת הרצת JOB למרצה
1. Manage Jenkins → Security → אפשר "Jenkins' own user database" + התר הרשמה זמנית, או צור משתמש ידנית: Manage Jenkins → Users → Create User (למשל `lecturer` / סיסמה שתמסור למרצה).
2. Manage Jenkins → Security → Authorization: **Matrix-based security**.
3. הוסף את `lecturer` עם ההרשאות: Overall/Read, Job/Read, Job/Build, Job/Workspace. 📸

### 6.2 גישה ל-Jenkins מהאינטרנט (URL)
הדרך הפשוטה — ngrok (ה-Jenkins שלנו רץ על פורט 8082):
```bash
ngrok http 8082
```
קבל URL ציבורי (למשל `https://xxxx.ngrok-free.app`) ושלח למרצה. השאר את ngrok רץ עד לבדיקה.
חלופות: Cloudflare Tunnel (`cloudflared tunnel --url http://localhost:8082`) או פתיחת פורט בראוטר.

### 6.3 הגשה בידיעון
שלח למרצה: קישור לריפו ב-GitHub, ה-URL של Jenkins, פרטי המשתמש `lecturer`, ומסמך הפרוטוקול.

---

## שלב 7: ניקוי (אחרי קבלת הציון!)

הרץ את הפייפליין עם `ACTION = destroy` — כל המשאבים ב-AWS יימחקו ולא תחויב.

---

## פתרון תקלות נפוצות

| בעיה | פתרון |
|------|--------|
| `terraform: command not found` | התקן Terraform במכונת ה-agent או הוסף ל-PATH של Jenkins |
| Ansible נכשל ב-SSH timeout | ודא שה-Security Group נוצר ושהמפתח הפרטי בנתיב שב-`variables.tf` |
| Validation מחזיר 000 | המתן — לפעמים ל-EC2 לוקח דקה; הפייפליין מנסה 10 פעמים |
| `UnauthorizedOperation` מ-AWS | בדוק שלמשתמש IAM יש `AmazonEC2FullAccess` |
| ngrok מתנתק | חשבון ngrok חינמי דורש הרשמה ו-authtoken |
