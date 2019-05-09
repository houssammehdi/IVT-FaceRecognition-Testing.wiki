**Author:** [Houssam Mehdi](https://github.com/houssam98)

# Adding Continuous Integration: Travis CI 

## Create .travis.yml in the project root with the following configuration:

```
dist: trusty
sudo: false
language: node_js
node_js:
 - "8"
 addons:
 apt:
   sources:
     - google-chrome
   packages:
     - google-chrome-stable
cache:
 directories:
    - ./node_modules
install:
 - npm install
script:
 - npm run test -- --no-watch --no-progress --browsers=ChromeHeadlessCI
 - npm run e2e -- --protractor-config=e2e/protractor-ci.conf.js
```

## Configure CLI for CI Testing in Chrome:

**We need to add a custom launcher called ChromeHeadlessCI in karma.conf.js:**
```
browsers: ['Chrome'],
customLaunchers: {
  ChromeHeadlessCI: {
    base: 'ChromeHeadless',
    flags: ['--no-sandbox']
  }
},
```

**Then, we need to add protractor-ci.conf.js file to the e2e folder:**

```
const config = require('./protractor.conf').config;
config.capabilities = {
  browserName: 'chrome',
  chromeOptions: {
    args: ['--headless', '--no-sandbox']
  }}; exports.config = config;
```

**Add test in e2e folder, app.e2e-spec.ts:**
```
 it('should display welcome message', () => {
   page.navigateTo();
   expect(page.getTitleText()).toEqual('Upload an image to Face Detect');
 });
```

## Starting the build:

**Commit and push to GitHub**
(`git commit`, `git push`)

**Log in to travis-ci.org and start the build:**

![](https://i.imgur.com/5RN1RD7.jpg)

![](https://i.imgur.com/jPTF6FV.jpg)

## Now everything is ready, we have added Travis CI to our project with a successful build!
```
Jasmine started
 workspace-project App
   ✓ should display welcome message
Executed 1 of 1 spec SUCCESS in 1 sec.
[15:10:36] I/launcher - 0 instance(s) of WebDriver still running
[15:10:36] I/launcher - chrome #01 passed
The command "npm run e2e -- --protractor-config=e2e/protractor-ci.conf.js" exited with 0.
```