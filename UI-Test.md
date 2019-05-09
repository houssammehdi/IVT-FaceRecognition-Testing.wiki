# Face Detect UI Testing.

**Author**: YASIR M. SULIMAN A.

***


## 1. Introduction

***
The process of software testing is becoming more and more complex due to new technologies and working methods and the increased complexity of IT systems. We are witnessing a significant development of testing perspectives, approaches, and techniques, the knowledge of which requires over-theoretical experience. 
Below I will try to show some examples of GUI testing tools, frameworks and solutions.

***

### 1.1 Selenium 
Selenium is a powerful tool automates browsers, what you do with it is entirely up to you. Primarily, Selenium is for automating web applications for testing purposes. The primary new feature since Selenium 2.0 is the integration of the WebDriver API. All you need are a Selenium WebDriver; and a collection of language specific bindings to drive a browser, the way it is meant to be driven. Selenium WebDriver is the successor of Selenium Remote Control which has been officially deprecated. WebDriver is designed to provide a simpler, more concise programming interface in addition to addressing some limitations in the Selenium-RC API. Selenium-WebDriver was developed to better support dynamic web pages where elements of a page may change without the page itself being reloaded. WebDriver’s goal is to supply a well-designed object-oriented API that provides improved support for modern advanced web-app testing problems. Selenium-WebDriver makes direct calls to the browser using each browser’s native support for automation. How these direct calls are made, and the features they support depends on the browser you are using. Using Selenium / Webdriver API, the mobile automation is therefore as easy as automation for a browser. Currently, Varity of frameworks and automation of testing solution successfully automate tests for nearly any android/IOS native, hybrid, or mobile web application based on Selenium-WebDriver API mechanisms and technics. 

***


### 1.2 Appium 
Appium is an open source test automation framework for use with native, hybrid and mobile web apps. It drives iOS, Android, and Windows apps using the WebDriver protocol. Appium is built on the idea that testing native apps shouldn't require including an SDK or recompiling your app. And that you should be able to use your preferred test practices, frameworks, and tools. Appium is an open source project and has made design and tool decisions to encourage a vibrant contributing community. The best thing we can say about it is that, it has no dependency on the Mobile OS or Mobile Application, meaning that your Appium scripts can run everywhere. For Automation Testing with Appium you will just need the APK or IPA file. Appium supports Native, Hybrid and Web application testing, and you can execute Appium scripts on Real Physical devices(iOS/Android), simulators (iOS) and emulators (Android). Under the hood, Appium is just wrapper that translates Selenium Webdriver commands into XCUITest for iOS and UiAutomator2 for Android. XCUITest and UiAutomator2 are Test frameworks for XCode and Android Studio respectively.
