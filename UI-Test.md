# Face Detect UI Test Case

Robot Script
------------

*** Settings ***
Suite Setup    Open Browser   firefox
Suite Teardown    Close Browser
Resource    seleniumLibrary.robot

*** Variables ***
${undefined}    

*** Test Cases ***
Test Case
    open    http://localhost:4200/
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Detect'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Detect'])[1]/following::input[1]    https://images.unsplash.com/photo-1531746020798-e6953c6e8e04?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&w=1000&q=80
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Detect'])[1]/following::button[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Happiness'])[1]/following::td[1]
    click    id=nav
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload a file'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload a file'])[1]/following::input[1]    C:\fakepath\photo-1531746020798-e6953c6e8e04[1]
    click    id=pic
    click    link=Identify
    click    id=url
    type    id=url    https://images.unsplash.com/photo-1531746020798-e6953c6e8e04?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&w=1000&q=80
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Identify'])[1]/following::span[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Identify'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Identify'])[1]/following::input[1]    A
    click    id=pic
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Identify'])[1]/following::span[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload an image to Face Identify'])[1]/following::span[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload a file'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Upload a file'])[1]/following::input[1]    C:\fakepath\photo-1531746020798-e6953c6e8e04[1].jpg
    click    link=Train
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[1]    A
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::button[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[1]
    doubleClick    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[1]    B
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[2]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[2]    C:\fakepath\photo-1531746020798-e6953c6e8e04[1].jpg
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[1]    ABC
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[3]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[3]    ABCD
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::button[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[3]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[2]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2]    WE
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[2]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[2]    GIRL
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[3]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[3]    NO
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[3]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[3]    ADMIN
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::button[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::button[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[1]    A
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[2]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[2]    B
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::button[1]
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Train Group'])[1]/following::input[1]
    type    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Train Group'])[1]/following::input[1]    A
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='Train Group'])[1]/following::button[1]
    click    link=About
    click    xpath=(.//*[normalize-space(text()) and normalize-space(.)='About'])[1]/following::img[1]
    click    id=home
    click    id=nav
    

Log
---

[info] Playing test case Untitled Test Suite / Face Detect Test Case
[info] Time: Fri May 03 2019 21:22:14 GMT+0200 (Central European Summer Time) Timestamp: 1556911334271
[info] OS: Windows Version: 10
[info] Browser: Chrome Version: 74.0
[info] If the test cannot start, please refresh the active browser tab
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[1] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[1] | ABC |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[3] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::input[3] | ABCD |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::button[1] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[3] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[2] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2] | WE |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[2] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[2] | GIRL |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[3] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create Person'])[1]/following::input[3] | NO |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[3] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[3] | ADMIN |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::button[1] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Add Person Image'])[1]/following::button[1] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Create PersonGroup'])[1]/following::input[2] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[1] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[1] | A |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[2] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::input[2] | B |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Get Person'])[1]/following::button[1] | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Train Group'])[1]/following::input[1] | |
[info] Executing: | type | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Train Group'])[1]/following::input[1] | A |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='Train Group'])[1]/following::button[1] | |
[info] Executing: | click | link=About | |
[info] Executing: | click | xpath=(.//*[normalize-space(text()) and normalize-space(.)='About'])[1]/following::img[1] | |
[info] Wait for the new page to be fully loaded
[info] Executing: | click | id=home | |
[info] Wait until the element is found
[error] Implicit Wait timed out after 10000ms
[error] Element id=home not found