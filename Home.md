# Develop Web UI Automation Test Framework

1) Install Java JDK to default location on windows PC. Once installed check that it is correctly installed by checking the java version. In command prompt enter: java -version. Add JAVA_HOME variable and path to the installation directory e.g. Variable Name: JAVA_HOME, Variable Value: C:\Program Files\Java\jdk1.7.0_79

2) Install IntelliJ Community Edition on windows PC

3) Install MAVEN - Download binary ZIP and follow installation instruction on MAVEN Apache website. Basically unzip to a location on your PC e.g. C:\Program Files\Apache Software Foundation\apache-maven-3.3.9. Then add MAVENS bin directory to your user PATH environment variable e.g Variable Name: PATH, Variable Value: C:\Program Files\Apache Software Foundation\apache-maven-3.3.9\bin. Then in the check that it is correctly installed by checking the Maven version. In command prompt enter: mvn --version 

4) Install Git to default location on windows PC. Once installed check that it is correctly installed by checking the version.  In command prompt enter: git --version 

5) Create a BitBucket or GitHub account. Then create an empty repository 

6) On your PC open the command prompt to clone the git repository to your local PC. First naviagte to the folder that you want to create the local repo into. Then type: git clone "URL that appears in bitbucket or GitHub site for your repo". (Enter your password) This will create a copy in the directory you have chosen.

7) Install Firefox to default location on windows PC. In the Firefox setting chnage it so that it doesn't update automatically. Search for the Firebug and Firepath plugins and install them.

8) Open IntelliJ and the project pom.xml. In there add the dependencies for selenium and junit as below:

```````<dependencies>```````
        ```````<dependency>```````
            ```````<groupId>org.seleniumhq.selenium</groupId>```````
            ```````<artifactId>selenium-java</artifactId>```````
            ```````<version>2.52.0</version>```````
        ```````</dependency>```````
        ```````<dependency>```````
            ```````<groupId>junit</groupId>```````
            ```````<artifactId>junit</artifactId>```````
            ```````<version>4.12</version>```````
        ```````</dependency>```````
```````</dependencies>```````

9) In the Test>Java folder create a java class file ending in the word "Test"

10) To enable the ability to run the same tests against different browsers add a "@Before" annotation and then a method as below:
`@Before`
    `public void setDriver(){`
        `String browserName = System.getenv("browser");`
        `if(browserName != null && browserName.equalsIgnoreCase("Chrome")){`
            `String encodedchromeDriverPath = GmailTest.class.getClassLoader().getResource("bin/chromedriver.exe").getPath();`
            `String decodedchromeDriverPath = null;`
            `try {`
                `decodedchromeDriverPath = URLDecoder.decode(encodedchromeDriverPath, "UTF-8");`
            `} catch (UnsupportedEncodingException e) {`
                `e.printStackTrace();`
            `}`
            `System.setProperty("webdriver.chrome.driver", decodedchromeDriverPath);`
            `driver = new ChromeDriver();`
        `}else{`
            `driver = new FirefoxDriver();`
        `}`
    `}`

11) To create a junit test add the "@Test" decorator/annotation and then enter a method under this e.g.:
`@Test`
    `public void gmailLoginShouldBeSuccessful(){`
    `}`

12) Identify functional requirements for the AUT/SUT and perform a manual test run to help create your automated tests to be able to create the automation steps

13) Create class files for each of the pages that make up the AUT/SUT e.g.
`public class SignInPage {`
    `WebDriverWait wait;`
    `public void fillInUserName(WebDriver driver, String userName) {`
        `WebElement emailTextBox = driver.findElement(By.id("Email"));`
        `emailTextBox.clear();`
        `emailTextBox.sendKeys(userName);`
        `WebElement nextButton = driver.findElement(By.id("next"));`
        `nextButton.click();`
    `}`
    `public void fillInPassword(WebDriver driver, String password) {`
        `wait = new WebDriverWait(driver, 30);`
        `wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("Passwd")));`
        `WebElement passwordTextBox = driver.findElement(By.id("Passwd"));`
        `passwordTextBox.sendKeys(password);`
    `}`
    `public EmailHomePage clickSignInButton(WebDriver driver) {`
        `WebElement signInButton = driver.findElement(By.id("signIn"));`
        `signInButton.click();`
        `return PageFactory.initElements(driver, EmailHomePage.class);`
    `}`
    `public static boolean doesSignInButtonExist(WebDriver driver) {`
        `return driver.findElement(By.id("signIn")).isDisplayed();`
    `}`
`}`

The page objects contain the actual selenium commands and the CSS/Xpath locators. See CSS/Xpath cheatsheet. You can also add in Explicit and implicit waits to wait for elements on the page to load before you interact with them

14) Instantiate the page object classes and enter the selenium commands to test the AUT/SUT e.g.

`public void gmailLoginShouldBeSuccessful(){`
        `SignInPage signInPage = WebUtil.goToSignInPage(driver);`
        `signInPage.fillInUserName(driver, "q20105@gmail.com");`
        `signInPage.fillInPassword(driver, "1211H4ck3d");`
        `EmailHomePage emailHomePage = signInPage.clickSignInButton(driver);`
        `Assert.assertTrue("Inbox link should be displayed",EmailHomePage.doesInboxLinkExist(driver));`
        `emailHomePage.SignOut(driver);`
        `Assert.assertTrue("Sign In button should be displayed",SignInPage.doesSignInButtonExist(driver));`
    `}`

The idea is to retrun a page object each time a user nagiates from one page to another e.g. EmailHomePage emailHomePage = signInPage.clickSignInButton(driver); To do this the page object methods use the PageFactory to return the page that is required. e.g.
    `public EmailHomePage clickSignInButton(WebDriver driver) {`
        `WebElement signInButton = driver.findElement(By.id("signIn"));`
        `signInButton.click();`
        `return PageFactory.initElements(driver, EmailHomePage.class);`
    `}`

The tests should contain the assertions to pass or fail the tests.

You should also add an @After annotation where you can create a method to close the browser after all the tests have run (After each test or all tests? TBC) e.g.:

    `@After`
    `public void tearDown(){`
        `driver.quit();`
    `}`

15) Run the tests from within IntelliJ and confirm they pass. (Right clik the test method name and choose Run or Debug) To check the tests are working locally outside of IntelliJ, in the command prompt navigate to the project directory and type: "mvn clean test". This should behave inthe same way as running the tests within IntelliJ.

16) Once you are happy the code is working and ready we can commit it to git by doing the following:
 - Navigate to the project directory
 - Type "git status" (to check the repositiry status this will error if not connection to git has been performed)
 - To integrate the project with Git for the first time type: "git init". This will initialize the empty Git repository
 - Type "git status" again. This will show the untracked files that are ready to be commited
 - In the list you may see several files/ directories that do not be commited as they are only part of your local repository and are not required if others were to pull down your code e.g. .DS_Store, .idea/, *.iml, target/ . These can be excluded from the commit by adding them to the .gitignore file. This file should be in your local project folder or git repo and can be opened in notepad. For example you can add the following:
 *.idea*
*.DS_Store*
gmail-webdriver-tests.iml
*target*

17) Save the .gitgnore file and return to the command prompt. Type "git status" again to see only the files that need to be added to the remote BitBucket/GitHub repo

18) Type "git add ." to add the files to track. (The file names should turn from red to green)

19) Type "git commit -m "and enter your commit message here" ". this will add yor files to the git staging area

20) Create a BitBucket or GitHub Repo and enter the following:
"git remote add origin https:\\user@bitbucket.org/username/projectname.git"
"git push -u origin --all" This pushes up the repo and it's refs for the first time
"git push -u orgin --tags" This pushes up any tags

If you get any errors here - make sure you document how you resolved them here for next time

21) Now we can categorise the test case using junit categories. You may want to do this so that you can run just a subset of your test cases e.g. P1, P2, Smoke Tests. For example to do this for a Critical category, then above the @Test annotation add a @Category({Critical.class}). The critical word will appear in red and you will ned to create this as an interface (You can create a categories folder to add these interfaces to). In the interface class file add a @RunWith(Categories.class) annotation and then a @Categories.IncludeCategory({Critical.class})

One additional step is to add prfiles into the pom.xml for the project e.g:
`<profiles>`
        `<profile>`
            `<id>All</id>`
            `<build>`
                `<plugins>`
                    `<plugin>`
                        `<groupId>org.apache.maven.plugins</groupId>`
                        `<artifactId>maven-surefire-plugin</artifactId>`
                        `<version>2.17</version>`
                        `<configuration>`
                            `<groups>com.appsenseca.categories.Critical, com.appsenseca.categories.Major</groups>`
                        `</configuration>`
                    `</plugin>`
                `</plugins>`
            `</build>`
        `</profile>`
        `<profile>`
            `<id>Critical</id>`
            `<build>`
                `<plugins>`
                    `<plugin>`
                        `<groupId>org.apache.maven.plugins</groupId>`
                        `<artifactId>maven-surefire-plugin</artifactId>`
                        `<version>2.17</version>`
                        `<configuration>`
                            `<groups>com.appsenseca.categories.Critical</groups>`
                        `</configuration>`
                    `</plugin>`
                `</plugins>`
            `</build>`
        `</profile>`
        `<profile>`
            `<id>Major</id>`
            `<build>`
                `<plugins>`
                    `<plugin>`
                        `<groupId>org.apache.maven.plugins</groupId>`
                        `<artifactId>maven-surefire-plugin</artifactId>`
                        `<version>2.17</version>`
                        `<configuration>`
                            `<groups>com.appsenseca.categories.Major</groups>`
                        `</configuration>`
                    `</plugin>`
                `</plugins>`
            `</build>`
        `</profile>`
    `</profiles>`

22) To test the categories in the command prompt Type "mvn -P All clean test" (Replace All with Critical or Major epending on the tests you want to run)

23) You can also generate a test report, to do this in the pom.xml file add the following:
`<reporting>`
        `<plugins>`
            `<plugin>`
                `<groupId>org.apache.maven.plugins</groupId>`
                `<artifactId>maven-surefire-report-plugin</artifactId>`
                `<version>2.17</version>`
                `<configuration>`
                    `<showSuccess>true</showSuccess>`
                `</configuration>`
            `</plugin>`
            `<plugin>`
                `<groupId>org.apache.maven.plugins</groupId>`
                `<artifactId>maven-jxr-plugin</artifactId>`
                `<version>2.5</version>`
            `</plugin>`
        `</plugins>`
    `</reporting>`
    
  24) To test the report is produced on the command prompt type: "mvn clean test site". Once the command is finished navigate to the project folder>target>site and open the surefire-report.html file, this should display the results of the test runs
  
  25) To integrating with Jenkins and have a CI server running on windows, you need to install the Jenkins windows installer. Once done and you have the application open at localhost, you can go ahead an create a job as follows:
  - Click New Item
  - Type Item Name
  - Choose Maven Project (Under Manage Jenkins>Manage Plugins you can install the MAVEN Integration plugin for Jenkins)
  - Click OK
  - Under Source Code Management choose Git
  - Enter the repository URL and Add the credentials
  - Under build triggers, choose Poll SCM e.g. H/2 * * * * When a change is pushed to git then this will check for the change based on the schedule and run the tests automatically
  - In the build section type pom.xml and for the Goals and options type clean test or -P Critical clean test to run just specific categories of tests
  - You can also use the categories to run different browser tests and pass these into the profiles, however one easy option as implemented in the code is to have an environment variable called browser that you can set to a bowser of your choice. To make this work you will need to create to identical Jenkins jobs and under check the This project is parameterised option. This will allow you to a parameter name and default value which can be used to automate running of different browsers.
  

