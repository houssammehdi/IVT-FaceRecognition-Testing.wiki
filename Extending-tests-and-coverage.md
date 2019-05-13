# What is BDD testing?

Behavioral Driven Development (BDD) is a software development approach that has evolved from TDD (Test Driven Development). It differs by being written in a shared language, which improves communication between tech and non-tech teams and stakeholders. In both development approaches, tests are written ahead of the code, but in BDD, tests are more user-focused and based on the system’s behavior.

# Adding Tests

Extended test files:
 * **about.component.spec.ts**
     
  
 ` it('should render the href link', async(() =>`

 `{`
      `const compiled = fixture.debugElement.nativeElement;`
      `expect(compiled.querySelector('a').href).toContain('https://github.com/houssam98/');`
    `}));`
 
  -Checks if the compiled native element has the specified "href" link.   

       it('should render the correct image', async(() => {
	    const compiled = fixture.debugElement.nativeElement;		  
      expect(compiled.querySelector('img').src).toContain('/assets/img/github.png');
	  }));

   -Checks the source of the image if it refers to the desired img source  

 * **detect.component.spec.ts**

	       it('should get json response from ', function() { 
	        	           component.getData_URL('https://res.cloudinary.com/demo/image/upload/w_200/lady.jpg');
	        	        expect(component.url).toContain("https://res.cloudinary.com/demo/image/upload/w_200/lady.jpg");
	        	      });
      -Calls the getData_URL with sample pic.
      Tests if the url for detect component is set correctly after getData method call
	 
	    
	

     ` it('should render the correct image', async(() => {`
    	    `const compiled = fixture.debugElement.nativeElement;`
    	    `expect(compiled.querySelector('img').src).toContain('/assets/img/facial-recognition.png');`
    	  `}));`

	-Checks the source of the image if it refers to the desired img source




 - **data.service.spec.ts**

	 

	    it('should have correct url and subscription key', () => {
	    	    const service: DataService = TestBed.get(DataService);
	    	    expect(service.detectFace_URL('https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTMPslf0TkXQodPR0VRWbrDdkXTz1Ase0q8dOa8VVA17Ect_uI4')).toBeTruthy();
	    	  });
	-Creates a mocked DataService and calls its "detectface_URL" method and checks if the correct data type was created
	
    ` it(should have as title 'AgeRecognition', () => {`
    	    `const fixture = TestBed.createComponent(AppComponent);`
    	    `const app = fixture.debugElement.componentInstance;`
    	    `expect(app.title).toEqual('AgeRecognition');`
    	  `});`
-Checks if the title of the Component is correct
* **app.component.spec.ts**

  

	    it('should render "Face API" header ', async(()=> {
	        const fixture = TestBed.createComponent(AppComponent);
	        fixture.detectChanges();
	        const compiled =fixture.debugElement.nativeElement;
	        expect(compiled.querySelector('a').textContent).toContain('Face API');
	      }));
	      
	-checks if header contains "Face API"

# **Code Coverage** 

_Description_:  
For modern web application development, having [dozens](http://en.wikipedia.org/wiki/Test-driven_development) of unit tests is not enough anymore. The actual [code coverage](http://en.wikipedia.org/wiki/Code_coverage) of those tests would reveal if the application is thoroughly stressed or not. For tests written using the famous [Jasmine](http://jasmine.github.io/) test library, an easy way to have the coverage report is via [Istanbul](http://gotwarlost.github.io/istanbul/) and [Karma](http://karma-runner.github.io/).

_We used_ :

 **ng test --no-watch --code-coverage** 
![Console log](https://github.com/azeghost/ivt-lab/blob/master/59955994_1029319353943805_7498905653482618880_n.png?raw=true)![Summary Code coverage Report ](https://github.com/azeghost/ivt-lab/blob/master/summary.png?raw=true)