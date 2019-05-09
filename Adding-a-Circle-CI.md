**Author:** Karray Mahdi

# Adding Continuous Integration: Circle CI 

### Step 1: Create a folder called .circleci at the project root.

### Step 2: In the new folder, create a file called config.yml with the following content:

```
version: 2
jobs:
  build:
    working_directory: ~/my-project
    docker:
      - image: circleci/node:8-browsers
    steps:
      - checkout
      - restore_cache:
          key: my-project-{{ .Branch }}-{{ checksum "package-lock.json" }}
      - run: npm install
      - save_cache:
          key: my-project-{{ .Branch }}-{{ checksum "package-lock.json" }}
          paths:
            - "node_modules"
      - run: npm run test -- --no-watch --no-progress --browsers=ChromeHeadlessCI
      - run: npm run e2e -- --protractor-config=e2e/protractor-ci.conf.js
```

**This configuration caches node_modules/ and uses npm run to run CLI commands, because @angular/cli is not installed globally. The double dash (--) is needed to pass arguments into the npm script.**

### Step 3: Commit your changes and push them to your repository.
### Step 4: Sign up for [Circle CI](https://circleci.com/) and add your project. Your project should start building.

## Starting the build:

**Commit and push to GitHub**
(`git commit`, `git push`)

**Log in to [Circle CI](https://circleci.com/) and start the build:**

![](https://i.imgur.com/mvEsSoU.jpg)
![](https://i.imgur.com/d8rhj9D.jpg)
As we see, it is successful 
## Now everything is ready, we have added Circle CI to our project with a successful build!
![](https://i.imgur.com/SxLKVAW.jpg)