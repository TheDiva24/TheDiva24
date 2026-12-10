<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Youssif H. Shrief, QA and test automation engineer" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br />

<p>
  <a href="https://www.linkedin.com/in/yossifshreif/"><strong>LinkedIn</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:yousafhany010@gmail.com">yousafhany010@gmail.com</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <span>Egypt</span>
</p>

<br />

## Background

Computer engineer and QA automation engineer working across UI, REST API, SQL database, and performance testing. I structure test frameworks around Page Object Model, explicit waits, thread-safe browser execution, and Allure reporting so failures point directly to the root cause.

<br />

## Featured work

### [E-Commerce-Website](https://github.com/TheDiva24/E-Commerce-Website)

Full-stack test suite for `automationexercise.com` built with Java 17, Maven, Selenium 4, RestAssured 5, TestNG, Log4j2, and Allure 2.

| Range | Layer | Implementation | Volume |
| :--- | :--- | :--- | ---: |
| `TC01–TC26` | UI end-to-end | Selenium 4, Page Object Model, `ThreadLocal` WebDriver, Chrome/Firefox/Edge + headless config | `26 specs` |
| `API01–API14` | REST API | RestAssured 5, Jackson JSON assertions, auth and endpoint contract coverage | `14 specs` |
| `DB & Plan` | Database and manual | Sakila SQL test cases, manual execution report, API report, formal test plan | `4 reports` |

<details>
<summary>Framework architecture</summary>

```text
Test Layer (TestNG)        TC01–TC26 (UI) · API01–API14 (REST)
  └─ BaseTest              @BeforeMethod driver setup · @AfterMethod teardown & Log4j2 logs
       └─ Page Objects     Locators and page actions separated from assertions
            └─ BasePage    Explicit waits · ad-iframe dismissal · JS click fallback
                 └─ Core   ThreadLocal DriverManager · WaitUtils · ConfigReader
```

</details>

<br />

## Tools and environments

| Domain | Stack |
| :--- | :--- |
| UI automation | Selenium 4 · Cypress |
| API testing | RestAssured 5 · Postman |
| Performance | Apache JMeter · k6 |
| Mobile and cloud | Appium · BrowserStack |
| Languages and data | Java · Python · SQL |
| Execution and reporting | TestNG · Maven · Allure 2 · Log4j2 · Git · GitHub Actions |

<br />

## Working principles

- **Separate test logic from page mechanics** — keep assertions in test classes and locators, waits, and recovery behavior in page objects
- **Match the layer to the check** — verify auth, payloads, and state changes at the API and SQL layers before exercising full browser journeys
- **Leave a clear trail on failure** — attach Allure steps, structured Log4j2 logs, and reproducible steps so defects close without back-and-forth
- **Review requirements before code lands** — surface ambiguous edge cases during planning rather than after release
