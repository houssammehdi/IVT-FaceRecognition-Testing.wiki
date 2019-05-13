# Face Detect UI Testing.

**Author**: [YASIR M. SULIMAN A.]( https://github.com/YasirKubarah)

***


## 1. Introduction

The process of software testing is becoming more and more complex due to new technologies and working methods and the increased complexity of IT systems. We are witnessing a significant development of testing perspectives, approaches, and techniques, the knowledge of which requires over-theoretical experience. 
Below I will try to show some examples of GUI testing tools, frameworks and solutions used in our UI testing.

### 1.1 Selenium 
Selenium is a powerful tool automates browsers, what you do with it is entirely up to you. Primarily, Selenium is for automating web applications for testing purposes. The primary new feature since Selenium 2.0 is the integration of the WebDriver API. All you need are a Selenium WebDriver; and a collection of language specific bindings to drive a browser, the way it is meant to be driven. Selenium WebDriver is the successor of Selenium Remote Control which has been officially deprecated. WebDriver is designed to provide a simpler, more concise programming interface in addition to addressing some limitations in the Selenium-RC API. Selenium-WebDriver was developed to better support dynamic web pages where elements of a page may change without the page itself being reloaded. WebDriver’s goal is to supply a well-designed object-oriented API that provides improved support for modern advanced web-app testing problems. Selenium-WebDriver makes direct calls to the browser using each browser’s native support for automation. How these direct calls are made, and the features they support depends on the browser you are using. Using Selenium / Webdriver API as an easy automation for a browser. Currently, Varity of frameworks and automation of testing solution successfully automate tests based on Selenium-WebDriver API mechanisms and technics. 

### 1.2 Robot
Robot Framework is a generic open source automation framework for acceptance testing, acceptance test driven development (ATDD), and robotic process automation (RPA). It has easy-to-use tabular test data syntax and it utilizes the keyword-driven testing approach. Its testing capabilities can be extended by test libraries implemented either with Python or Java, and users can create new higher-level keywords from existing ones using the same syntax that is used for creating test cases. Robot Framework is operating system and application independent. The core framework is implemented using Python and runs also on Jython (JVM) and IronPython (.NET). **SeleniumLibrary** [, be sure it exists before you work with Robot framework,](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/log.html) is a web testing library for Robot Framework. Robot Framework itself is open source software released under Apache License 2.0, and most of the libraries and tools in the ecosystem are also open source. 

To be continue ....

***


## 2- [IVT-FaceRecognition](https://github.com/houssam98/FaceRecognition) Software Testing Development.
### 2.1 Planing
As the current project is a small school project, we used a simple testing development plan, from three stages only, as shown below.
 
**2.1.1 Requirements, and Specifications**
As a first step to get familiar with the project, read the documentation, try to run the project, do some basic testing or use cases (as the project has a UI) based on [Client story](https://github.com/houssam98/IVT-FaceRecognition-Testing/wiki), creating UI tests (Selenium, Sikuli, Appium...), and formulate the GUI testing specifications _in the scope of_ creating integrated test cases for the dynamic verification of GUI behavior, within the concept of black box testing. So, there is no need for further information about the internal structure or the implementation classes. 

### 2.2 Implementation and Execution

**2.2.1 Smoke Test**
 Is fast preliminary test for selective test cases before going more deeply (Go/Not Go)
  When test execution is started, the Robot framework first parses the test data. It then utilizes keywords provided by the test libraries to interact with the system under test. Libraries can communicate with the system either directly or using other test tools as drivers. Test execution is started from the command line. As a result you get report and log in HTML format as well as an XML output. These provide extensive look into what your system does.

![smokeTest.jpg ](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/smokeTest.jpg)

**2.2.2 Manual Test**
![Client story - maual test 1](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/ClientStory-ManualTest/11a6d11126d50f04f123ea61efa4fe4c.0.png)

![[Client story - maual test 2](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/ClientStory-ManualTest/55f9b8be3495160b8401bdda521cc375.0.png)

![Client story - maual test 3](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/ClientStory-ManualTest/6bf23a1165f35a3e0b27cdd2838de29a.0.png)

**2.2.3 Capture/Record-Play/Verify Testing Approach**
Before running a recorded test, make sure the initial conditions are the same as those when you started recording. For instance, a web test almost always requires that a web browser is running and the needed page is open. In our case, to launch the browser and open the tested web page, we use the Run Browser operation at the beginning of the test, then will start executing test commands, the test will simply repeat the recorded actions, until the test ends.
![capture-play](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/captur-play.jpg)

**2.2.4 Keyword Testing Approach**
In keyword-driven tests, every action to be performed (a mouse click, keystroke, and so on) is described by a keyword.

![capture-play-verify](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/captur-pla-verify.jpg)

### 2.3 Evaluation
All local machine test results manually, and automated were [100% Successful](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/IVT%20FR%20TestReport.pdf), The test cases had been done, in Local Machine Host Windows 10 (x64) Education Edition, build 16299, Angular-CL Local server - Chrome browser - Version 74.0.3729.131 (Official Build) (64-bit), and 1366x768 pixl screen resolution.
Further testing need to be done with different hosts, operating systems, web-servers, browsers, and screen resolutions.
Due to the current local server running environment the [cloud cross browsers test did not work.](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/CrossBrowsersTest.jpg)

### 2.3.1 Conclusions and Suggestions 
**Conclusion** All the created structured script library for testing, those tests can be reused smoothly and automated latter any time smoothly by changing the parameters and variables at the chosen check-points as we work with normal libraries API. Even more complete parameters/variable data-sets can be used,Thanks for automation, as first step for Data-driven testing approach.
**Recommendation** All test cases can be wrapped into one test suit, to be done latter after launching the project to a web-server. Data-driven testing approach can also be done, and test project complete database can be generated and documented. Even more advanced Model-testing approach can be implemented -----> 
To be continue ....
***
## **Appendix:**

Some of the [IVT-FaceRecognition-Testing](https://github.com/houssam98/IVT-FaceRecognition-Testing) scripts, log files, reports, and multimedia can be found [here ](https://github.com/houssam98/IVT-FaceRecognition-Testing/tree/master/UI%20Testing%20scripts)
***
![codes-scripts](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/blob/master/UI%20Testing%20scripts/codes.jpg)
[Additional Materials](https://github.com/YasirKubarah/IVT-FaceRecognition-Testing-1/tree/master/UI%20Testing%20scripts)
