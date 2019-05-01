# Guide for Starting SonarQube and Analysis  :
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

