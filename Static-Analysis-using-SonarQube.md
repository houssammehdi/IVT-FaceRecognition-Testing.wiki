![](https://imgur.com/a/UukdVJ1)# Guide for Starting SonarQube and Analysis  :
### - SonarQube 
Start  SonarQube and wait until the three main components (Compute engine, Search server, Web server) of the SonarQube server are ready.
Open the site http://localhost:9000/ in the browser, where you can see the (currently empty) SonarQube dashboard.
### - Analysis
SonarQube analysis can be easily executed using SonarTS 
1. Install SonarQube Scanner and be sure you can call sonar-scanner from the directory where you have your source code
2. Install SonarTS ( npm install -g sonarqube-scanner)
3. If missing, install node.js on the machine where you run analysis
4. In your project, make sure to have typescript as a project dependency or dev dependency. If it's not the case, add it : 

`cd your-project-folder`

`npm install -D typescript`

`npm install -D sonarqube-scanner`

5. Run your analysis with the SonarQube Scanner by executing the following command from the root directory of the project:  
             sonar-scanner 
6. Open the dashboard http://localhost:9000/, where the project 
7. Age-recognition project should appear if the analysis was successful.

***
> Please note that  You should work with our GitHub repository by creating a local clone (https://github.com/houssam98/FaceRecognition)



### Static Analysis:
Static program analysis is the analysis of computer software that is performed without executing programs. The process provides an understanding of the code structure and can help to ensure that the code adheres to industry standards

### Static Analysis tool : 
SonarQube is a code quality management platform. It can check coding conventions, duplicated code, test coverage, code complexity, potential bugs, and vulnerabilities. It stores the results of previous analyses in a database, making it possible to produce reports and evolution graphs.

When we applied Static Analysis using SonarQube tool on our age-recognition project, the analysis is showed up on the SonarQube dashboard where we could see the bugs and code smells we have.
![](https://i.imgur.com/XuoRu7S.jpg)
As we see from the Analysis, the test is passed and the project contains 3 bugs and 9 code smells.


## Bugs :
![]((https://i.imgur.com/uJG65C4.jpg))