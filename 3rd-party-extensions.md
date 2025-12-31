# Integrations

## Build tools

* Jenkins: [testng-plugin-plugin](https://github.com/jenkinsci/testng-plugin-plugin)
* Maven: [maven-surefire](https://github.com/apache/maven-surefire/)
* Gradle: [Test:useTestNG()](https://docs.gradle.org/current/dsl/org.gradle.api.tasks.testing.Test.html#org.gradle.api.tasks.testing.Test:useTestNG())
* Kobalt: [test task...](http://beust.com/kobalt/plug-ins/index.html)
* Ant: [testngtasks](http://testng.org/doc/ant.html)

## IDE

* Eclipse: [testng-eclipse](https://github.com/cbeust/testng-eclipse)
* IntelliJ IDEA: [Testing Frameworks](http://www.jetbrains.com/idea/help/testing-frameworks.html) - [Sources](https://github.com/JetBrains/intellij-community/tree/master/plugins/testng)
* Netbeans: [Testing](http://wiki.netbeans.org/TestNG)

## Continuous Integration servers

* Jenkins: [testng-plugin](https://wiki.jenkins-ci.org/display/JENKINS/testng-plugin)

## Frameworks

* SBT: [sbt-testng](https://github.com/sbt/sbt-testng)
* Arquillian: [arquillian-testng-container](http://arquillian.org/modules/core-platform/)
* QAF: [QMetry Automation Framework](https://qmetry.github.io/qaf/)
* JavaEE: [TomEE](https://tomee.apache.org/developer/testing/applicationcomposer/index.html)

# Extensions

## Injection
* Guice: [TestNG native](http://testng.org/doc/documentation-main.html#guice-dependency-injection)
* Spring: [spring-test](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#testcontext-support-classes-testng)
* Dagger: [dagger-testng](https://github.com/jinahya/dagger-testng)
* HK2: [hk2-testng](https://java.net/projects/hk2/sources/git/show/hk2-testing/hk2-testng)

## Listener
* [TestNG Foundation](https://github.com/sbabcoc/TestNG-Foundation):  
  * ListenerChain - Ordered invocation of chained listeners
  * ArtifactCollector - Capture client-specified artifacts when tests fail
  * ExecutionFlowController 
    * propagates test result attributes:  
    [_before_ method] → [test method] → [_after_ method]
    * attaches retry analyzers via the service loader
    * assigns global per-method timeout interval
    * enables class-specific method interception
* [JIRA Known issue](https://github.com/orshachar/known-issue)
* [testng-annotations](https://github.com/cpjust/testng-annotations) contains additional annotations:
  * Versions available on [Maven Central](https://central.sonatype.com/artifact/io.github.cpjust/testng-annotations/versions)
  * `@ExcludeOnEnv` and `@IncludeOnEnv` - Filter which tests to run on specified environments.

## Reporters / Loggers

* logback: [Appender for TestNG Reporter](https://github.com/sbabcoc/logback-testng)
* json: [QAF Reporter](https://qmetry.github.io/qaf/latest/qaf_reporting.html)
* dashboard: [Allure Framework](http://allure.qatools.ru/) / [Report portail](http://reportportal.io/#documentation/Test-framework-integration%3Etestng)
* pdf: [PDF report plugin for TestNG](https://github.com/uttesh/pdfngreport)
* html: [HTML/XML reporting plugin for TestNG - ReportNG](https://github.com/testng-team/reportng)
* html/selenium: [Open-Source Reports API for Java - ExtentReports](https://github.com/anshooarora/extentreports)
* html/selenium: [report4s](https://github.com/harmin-parra/report4s)
* xslt: [Pretty Reports for TestNG](https://github.com/prash-akella/reporty-ng) / [TestNG Results Parser](https://github.com/tupilabs/testng-parser)
* testng/selenium: [Graphical TestNG Reporting](http://automationtestingutilities.blogspot.fr/p/reporting.html)
* video: [Video Recorder for UI Tests](https://github.com/SergeyPirogov/video-recorder-java)
* extensible artifact capture: [TestNG Foundation](https://github.com/sbabcoc/TestNG-Foundation) 

## Data provider extension

* XML/CSV/Excel/Json/DB: [QMetry Automation Framework](https://qmetry.github.io/qaf/latest/maketest_data_driven.html)
* csv/json: [test-data-provider](https://github.com/superproxy/test-data-provider)
* Benerator: [Feed4TestNG](http://databene.org/feed4testng)
* [testng-annotations](https://github.com/cpjust/testng-annotations) contains additional annotations:
  * Versions available on [Maven Central](https://central.sonatype.com/artifact/io.github.cpjust/testng-annotations/versions)
  * The following data provider annotations work almost the same as their JUnit counterparts:
    * `@CsvSource`
    * `@EmptySource`, `@NullSource`, `@NullAndEmptySource`, `@ValueSource`

## Testing on Mobile?

* [android-testng](https://github.com/LemonadeLabInc/android-testng)
* [Appium](http://appium.io/)

## Assertions libraries

* [AssertJ](https://joel-costigliola.github.io/assertj)
* [java-power-assert](https://github.com/jkschneider/java-power-assert)
* [LambdaTest](https://github.com/lefou/LambdaTest)
* [JsonUnit](https://github.com/lukas-krecan/JsonUnit)

## BDD

* [QAF-BDD](https://qmetry.github.io/qaf/latest/bdd-syntax.html) - Pure TestNG implementation for BDD including Gherkin
* [JBehave](http://jbehave.org/)
* [Cucumber JVM](https://cucumber.io/) - https://github.com/igniteram/testng-cucumber
* [JGiven](http://jgiven.org/)

## Performance
* [QuickPerf](https://github.com/quick-perf/quickperf/): quickly evaluate some performance properties

## Integration test

* [Citrus Framework](http://citrusframework.org/)

## Automatic retry

* extensible retry manager: [TestNG Foundation](https://github.com/sbabcoc/TestNG-Foundation)

## Method timeout

* method timeout management: [TestNG Foundation](https://github.com/sbabcoc/TestNG-Foundation)

## Need mocks?

* [Mockito](http://mockito.org)
* [PowerMock](https://github.com/jayway/powermock)

## Use Selenium?

* [Fluentlenium](http://fluentlenium.org/)
* [SeLion](http://paypal.github.io/SeLion/index.html)
* [Selenide](http://selenide.org)
* [LambdaTest](https://github.com/LambdaTest/Java-TestNG-Selenium)
* [BrowserStack](https://github.com/browserstack/testng-browserstack)
* [testIT WebTester](https://github.com/testIT-WebTester)
* [Selenium Foundation](https://github.com/sbabcoc/Selenium-Foundation) protects your automation from StaleElementReferenceException

# And maybe more...
On [OpenHUB](https://www.openhub.net/p?ref=homepage&query=testng).ng).