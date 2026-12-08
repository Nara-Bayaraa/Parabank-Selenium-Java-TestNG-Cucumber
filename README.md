# ParaBank BDD Test Automation | Selenium, Java, TestNG, Cucumber

[![Selenium Tests](https://github.com/Nara-Bayaraa/Parabank-Selenium-Java-TestNG-Cucumber/actions/workflows/selenium-tests.yml/badge.svg)](https://github.com/Nara-Bayaraa/Parabank-Selenium-Java-TestNG-Cucumber/actions/workflows/selenium-tests.yml)

End-to-end UI tests for the login and registration flows of [ParaBank](https://parabank.parasoft.com/parabank/index.htm), a demo online banking app. Written in plain-English Gherkin, run by TestNG, and checked automatically by GitHub Actions on every push.

## At a glance

- **9 scenarios** across login and registration, positive and negative cases
- **Runs in CI** on every push and pull request, with headless Chrome
- **Fresh test data every run**, so registration never collides with an old user
- **Failed scenarios rerun on their own** with one command
- **Screenshot on failure**, saved and uploaded as a CI artifact
- **Cross-browser** through one flag: Chrome, Firefox, Edge, Safari

## Tech stack

| Tool | Version | Used for |
|---|---|---|
| Java | 17 | Language |
| Maven | 3.9+ | Build and dependencies |
| Selenium WebDriver | 4.18 | Browser automation |
| Cucumber | 7.15 | BDD with Gherkin feature files |
| TestNG | 7.9 | Test runner |
| WebDriverManager | 5.7 | Downloads the right browser driver |
| DataFaker | 2.1 | Random, realistic test data |
| GitHub Actions | | CI pipeline |

## How it's built

**Page Object Model with Page Factory.** Each page is one class with its locators and actions. When the UI changes, I fix one file, not every test.

**Declarative feature files.** Scenarios describe what the user does, not which button gets clicked. Expected error messages live in `configuration.properties`, so a wording change on the site is a one-line fix.

**Fresh browser per scenario.** The `@Before` hook clears cookies, and the `@After` hook quits the driver. No scenario depends on what the one before it left behind.

**Test data factory.** `TestDataFactory` wraps DataFaker behind simple methods like `generateUsername()`. Steps stay readable, and every registration uses a new user.

**Config you can override.** `ConfigReader` checks Maven system properties first, then the properties file. That's how `-Dbrowser=firefox` works without touching code.

**CI-aware driver.** `DriverManager` reads the `CI` environment variable. On GitHub Actions, Chrome runs headless at 1920x1080. Locally, the browser stays visible for debugging.

## Test coverage

| Feature | Scenarios |
|---|---|
| Login | Valid login, empty username and password, empty username, empty password, invalid credentials |
| Registration | Valid registration with generated data, missing first name, missing last name, username already taken |

Tags: `@smoke` for the critical path, `@regression` for full coverage.

## CI pipeline

The workflow in [`.github/workflows/selenium-tests.yml`](.github/workflows/selenium-tests.yml) runs on every push and pull request to `main`, and can be started by hand.

1. Sets up Java 17 with a Maven dependency cache
2. Runs `mvn -B clean test` with headless Chrome
3. Uploads the Cucumber report and any failure screenshots as artifacts, even when tests fail

## Run it locally

**You need:** Java 17, Maven 3.9 or higher, and Google Chrome.

```bash
git clone https://github.com/Nara-Bayaraa/Parabank-Selenium-Java-TestNG-Cucumber.git
cd Parabank-Selenium-Java-TestNG-Cucumber
mvn clean test
```

Run one suite:

```bash
mvn clean test -Dcucumber.filter.tags="@smoke"
mvn clean test -Dcucumber.filter.tags="@regression"
```

Run in another browser:

```bash
mvn clean test -Dbrowser=firefox
mvn clean test -Dbrowser=edge
```

Rerun only the scenarios that failed last time:

```bash
mvn test -Dtest=ReRunner
```

## Reports

| Output | Location |
|---|---|
| HTML report | `target/cucumber-reports/cucumber.html` |
| JSON report | `target/cucumber-reports/cucumber.json` |
| Failed scenarios list | `target/failedTests.txt` |
| Failure screenshots | `target/screenshots/` |

## Project structure

```text
src/main/java/com/qaportfolio
├── pages
│   ├── LoginPage.java
│   └── RegisterPage.java
└── utils
    ├── BrowserUtils.java
    ├── ConfigReader.java
    ├── DriverManager.java
    └── TestDataFactory.java

src/main/resources
└── configuration.properties

src/test/java/com/qaportfolio
├── runners
│   ├── TestRunner.java
│   └── ReRunner.java
└── stepdefinitions
    ├── Hook.java
    ├── LoginSteps.java
    └── RegisterSteps.java

src/test/resources/features
├── login.feature
└── register.feature
```

## Author

Nara Bayaraa, QA Automation Engineer based in Chicago, IL

- GitHub: https://github.com/Nara-Bayaraa
- LinkedIn: https://linkedin.com/in/Nara-Bayaraa
- Email: nara.byra@gmail.com
