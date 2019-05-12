### Author: Mahdi Karray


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
> Please note that  You should work with our GitHub repository by creating a local clone (https://github.com/houssam98/IVT-FaceRecognition-Testing)

# Analysis :

### Static Analysis:
Static program analysis is the analysis of computer software that is performed without executing programs. The process provides an understanding of the code structure and can help to ensure that the code adheres to industry standards

### Static Analysis tool : 
SonarQube is a code quality management platform. It can check coding conventions, duplicated code, test coverage, code complexity, potential bugs, and vulnerabilities. It stores the results of previous analyses in a database, making it possible to produce reports and evolution graphs.

When we applied Static Analysis using SonarQube tool on our age-recognition project, the analysis is showed up on the SonarQube dashboard where we could see the bugs and code smells we have.
![](https://i.imgur.com/XuoRu7S.jpg)
As we see from the Analysis, the test is passed and the project contains 3 bugs and 9 code smells.


## Bugs :
![](https://i.imgur.com/uJG65C4.jpg)
We have 3 bugs to be fixed: 
* The first two bugs can be fixed by adding "alt" attribute  to the Images tags  

    -  In general, The required alt attribute specifies an alternate text for an image if the image cannot be displayed

     **Common reasons for that include:**

         1. The image can no longer be found
         2. Visually impaired users using a screen reader software
         3. Images loading is disabled, to reduce data consumption on mobile phones
         4. Empty alt attributes are not allowed

	**Noncompliant Code Example:**

         <img src="foo.png" />

         <img src="foo.png" alt="" /> 
	**Compliant Solution:**

        <img src="foo.png" alt="Some textual description of foo.png" />


  **Solution:**

            Before : <img id="pic" [src]="url" height="400" width="400"><br/>
            After :<img id="pic" alt="description of image" [src]="url" height="400" width="400"><br/>



* The third bug can be fixed by removing the  function that doesn’t return anything 
     - In general, The output of functions that don't return anything should not be used

   
       **Noncompliant Code Example:**
      
           function foo() {

            console.log("Hello, World!");

             }

           a= foo();

       **Compliant Solution**

           function foo() {

              console.log("Hello, World!");

             }

            foo();

### Analysis after fixing bugs: 
***
![](https://i.imgur.com/5xgTsCU.jpg)
As we see here, the number of bugs was 3 and after fixing the reported bugs we don’t have any bugs remain .

![](https://i.imgur.com/KUVWSqB.jpg)


## Code smells: 

![](https://i.imgur.com/90bA0ap.jpg)

* Some of the code smell can be fixed by removing the "align" attribute from the HTML code 
    - With the advent of HTML5, many old attributes were deprecated. To ensure the best user experience, deprecated attributes should not be used. This rule checks for the following deprecated attributes, where CSS should be used instead.
       **Solution: **
         
          1) add id’s to the tags in the HTML code  
          2) add "align" attribute in the style file (.css file)
          Example : 
             Exmp.Html : <div class="container" id=”container1”>
             Exmp.css : #container1{align="center"}

   

* We have also empty block code smell. They are useless and prevent readability of the code. They should be removed or completed with real code.


### Analysis after fixing code smells :

***


![](https://i.imgur.com/FMcbvsa.jpg)
As we see, the number of code smell is 0.

![](https://i.imgur.com/0Ll8XiM.jpg)



