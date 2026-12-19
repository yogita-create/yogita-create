<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,50:0F3D1F,100:00FF41&height=220&section=header&text=%3E_%20Yogita%20Sawant&fontSize=52&fontColor=00FF41&fontAlignY=40&desc=QA%20Engineer%20%7C%20Test%20Automation%20%7C%20Breaking%20things%20professionally&descAlignY=62&descSize=17&descColor=ffffff" alt="header" />

<a href="https://github.com/yogita-create">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=2500&pause=900&color=00FF41&background=00000000&center=true&vCenter=true&width=900&height=50&lines=%24+whoami+%E2%86%92+QA+Engineer+%7C+MCA+Student;%24+run+--suite+selenium+java+testng;%24+curl+-X+GET+%2Fapi%2Fusers+%E2%86%92+200+OK;%24+SELECT+*+FROM+bugs+WHERE+status%3D'open'%3B;%24+git+commit+-m+%22fix%3A+found+the+bug+before+users+did%22" alt="typing" />
</a>

<br/>

<img src="https://img.shields.io/badge/STATUS-OPEN_TO_WORK-00FF41?style=for-the-badge&labelColor=000000"/>
<img src="https://img.shields.io/badge/ROLE-SDET_%7C_QA_ENGINEER-00FF41?style=for-the-badge&labelColor=000000"/>
<img src="https://img.shields.io/badge/BASE-PUNE,_INDIA-00FF41?style=for-the-badge&labelColor=000000"/>

<br/><br/>

<a href="https://www.linkedin.com/in/yogita-sawant-webdev/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:yogitasawant2004@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=yogita-create&label=VISITORS&color=00FF41&style=for-the-badge&labelColor=000000" alt="views"/>

</div>

---

## `~/about` &nbsp; 🖥️

```bash
yogita@qa-lab:~$ whoami
Yogita Sawant

yogita@qa-lab:~$ cat about.txt
QA Engineer + MCA student. 1+ year testing real web apps.
Manual -> Automation -> API -> SQL. I find the bug before the user does.

yogita@qa-lab:~$ cat status.txt
[x] Selenium + Java + TestNG automation
[x] API testing with Postman
[x] SQL / MongoDB data validation
[x] Agile + JIRA defect lifecycle
[ ] Playwright + Cypress        <- learning
[ ] CI/CD + JMeter              <- learning

yogita@qa-lab:~$ echo $LOOKING_FOR
SDET / Automation Test Engineer / QA Engineer
```

---

## `~/skills` &nbsp; ⚙️

```java
public class Yogita implements QAEngineer {

    String[] automation   = {"Selenium WebDriver", "Java", "TestNG", "Maven"};
    String[] api          = {"Postman", "REST APIs"};
    String[] database     = {"SQL", "MySQL", "MongoDB"};
    String[] testing      = {"Functional", "Regression", "Smoke", "Sanity", "Integration"};
    String[] process      = {"Agile", "JIRA", "SDLC", "STLC"};
    String[] debugging    = {"Chrome DevTools", "Log Analysis", "Root Cause Analysis"};
    String[] learningNow  = {"Playwright", "Cypress", "C#", "JMeter", "CI/CD"};

    public void work() {
        while (appHasBugs()) {
            findBug();
            reportInJira();
            retestAfterFix();
        }
    }
}
```

<div align="center">

<img src="https://skillicons.dev/icons?i=java,maven,selenium,postman,mysql,mongodb,js,react,nodejs,python,git,github,jira,vscode&theme=dark" alt="skills" />

</div>

---

## `./run_tests.sh` &nbsp; 🧪

```text
$ mvn test -Dsuite=yogita-skills.xml

[INFO] Running TestNG suite: QA Engineer Profile
-----------------------------------------------------
 test_selenium_automation ............... PASSED
 test_testng_framework .................. PASSED
 test_api_testing_postman ............... PASSED
 test_sql_data_validation ............... PASSED
 test_regression_and_smoke .............. PASSED
 test_defect_reporting_jira ............. PASSED
 test_log_analysis_debugging ............ PASSED
 test_playwright_cypress ................ IN PROGRESS
 test_cicd_pipeline ..................... IN PROGRESS
-----------------------------------------------------
[INFO] BUILD SUCCESS  |  Hire() = true  😉
```

---

## `~/workflow` &nbsp; 🔄

```mermaid
flowchart LR
    A([Requirement]) --> B[Test Cases]
    B --> C[Manual Testing]
    C --> D[Selenium + TestNG<br/>Automation]
    D --> E[API Checks<br/>Postman + SQL]
    E --> F{Bug found?}
    F -- yes --> G[Log in JIRA]
    G --> H[Retest + Regression]
    H --> F
    F -- no --> I([Release Sign-off])
    style A fill:#000,stroke:#00FF41,color:#00FF41
    style I fill:#000,stroke:#00FF41,color:#00FF41
    style F fill:#0F3D1F,stroke:#00FF41,color:#fff
    style G fill:#3D0F0F,stroke:#ff4141,color:#fff
```

---

## `~/projects` &nbsp; 🚀

<table>
<tr>
<td width="50%" valign="top">

### 🧠 Cerebro
**RAG-based PDF Q&A web app**

`React` `Node.js` `Express` `MongoDB Atlas` `Groq API`

**🧪 QA work**
- Selenium + Java + TestNG tests for login and document upload
- Functional and integration testing of auth, PDF processing and Q&A
- MongoDB data checked against the UI
- Session and document-ID bugs found through logs and API responses

</td>
<td width="50%" valign="top">

### 🚦 SRSS
**Smart Road Surveillance System**

`Python` `OpenCV` `YOLOv8`

**🧪 QA work**
- Functional testing with multiple video inputs
- Threshold testing across detection confidence levels
- Expected vs. actual comparison to find false positives and negatives
- Re-tested after each tuning change

</td>
</tr>
</table>

---

## `~/bug-report.md` &nbsp; 🐞

<details>
<summary><b>$ cat BUG-101.md</b></summary>

```yaml
bug_id:       BUG-101
title:        Session expires right after login on page refresh
severity:     High
priority:     P1
environment:  Chrome | Windows 11 | QA build
steps:
  - Log in with valid credentials
  - Refresh the page
expected:     User stays logged in
actual:       User logged out, redirected to login
evidence:     [screenshot, console log, network response]
status:       Open -> In Progress -> Fixed -> Retested -> Closed
```

</details>

<details>
<summary><b>$ cat LoginTest.java</b></summary>

```java
public class LoginTest extends BaseTest {

    @Test(description = "Valid user can log in")
    public void validLogin() {
        driver.get(baseUrl + "/login");
        driver.findElement(By.id("email")).sendKeys("user@test.com");
        driver.findElement(By.id("password")).sendKeys("Test@123");
        driver.findElement(By.cssSelector("button[type='submit']")).click();

        Assert.assertTrue(driver.getCurrentUrl().contains("/dashboard"));
    }
}
```

</details>

---

## `~/stats` &nbsp; 📊

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=yogita-create&show_icons=true&theme=radical&hide_border=true&bg_color=000000&title_color=00FF41&icon_color=00FF41&text_color=ffffff" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=yogita-create&layout=compact&theme=radical&hide_border=true&bg_color=000000&title_color=00FF41&text_color=ffffff" />

<img src="https://streak-stats.demolab.com?user=yogita-create&theme=dark&hide_border=true&background=000000&ring=00FF41&fire=00FF41&currStreakLabel=00FF41" />

<img src="https://github-profile-trophy.vercel.app/?username=yogita-create&theme=matrix&no-frame=true&row=1&column=6" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=yogita-create&bg_color=000000&color=00FF41&line=00FF41&point=ffffff&area=true&hide_border=true" />

</div>

---

## `~/git log --oneline` &nbsp; 🎓

```text
a1f9c3e (HEAD) MCA, Warana University, Kolhapur ............ 2025 - 2027
7d2b8a0        QA Intern, Webmobi360 ........................ 2025 - 2026
3c5e1b7        BCA, Shivaji University, Kolhapur ............ 2022 - 2025
9e0d4f2        MCA Class Rep + Technical Coordinator, SACA Committee
```

---

<div align="center">

```bash
$ echo "If it can break, I'll find it."
If it can break, I'll find it. 🐞
```

**📫 Open to SDET / QA roles. Say hi!**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FF41,50:0F3D1F,100:000000&height=110&section=footer" />

</div>
