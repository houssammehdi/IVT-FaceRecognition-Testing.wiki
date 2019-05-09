**Author:** [Houssam Mehdi](https://github.com/houssam98)

# Adding BDD tests: Jasmine framework + Karma test runner

Angular CLI is configured to download and install everything we need for the Jasmine framework when a project is created. 

## Starting Karma:

* **`ng test`**

This command start the Karma test runner and builds the app in watch mode: Karma will open in the browser and we can see if our tests are successful.

![](https://lh6.googleusercontent.com/V8iEtafPQZTJFnOiJccPsWhB4qtrOGQ6JMz1nyZgFH3PUALoVO1DGDzdE_gHLaJQ1PIgGbSZulJ5NeiCLo6T2nLN5afYJKVaNDLseIoQWlqzLCrz3Tbmy91tfP9Xhc2Nzizrwn22)

## Test files: 

Now we need to write the tests that we want to run on each component: this is done in the component.spec.ts file for each of the components. 

* **app.component.spec.ts**

```
 it('should create the app', () => {
   const fixture = TestBed.createComponent(AppComponent);
   const app = fixture.debugElement.componentInstance;
   expect(app).toBeTruthy();
 });
 it(`should have as title 'AgeRecognition'`, () => {
   const fixture = TestBed.createComponent(AppComponent);
   const app = fixture.debugElement.componentInstance;
   expect(app.title).toEqual('AgeRecognition'); 
});
```

* **detect.component.spec.ts**

```
it('should create', () => {
   expect(component).toBeTruthy();
 });

 it('should render title in a h1 tag', () => {
   const fixture = TestBed.createComponent(DetectComponent);
   fixture.detectChanges();
   const compiled = fixture.debugElement.nativeElement;
   expect(compiled.querySelector('h1').textContent).toContain('Upload an image to Face Detect');
 });
```

* **identify.component.spec.ts**

```
it('should create', () => {
   expect(component).toBeTruthy();
 });

 it('should render title in a h1 tag', () => {
   const fixture = TestBed.createComponent(IdentifyComponent);
   fixture.detectChanges();
   const compiled = fixture.debugElement.nativeElement;
   expect(compiled.querySelector('h1').textContent).toContain('Upload an image to Face Identify');
 });
```

* **train.component.spec.ts**

```
 it('should create', () => {
   expect(component).toBeTruthy();
 });
```

* **table.component.spec.ts**

```
it('should create', () => {
   expect(component).toBeTruthy();
 });
```

* **about.component.spec.ts**

```
it('should create', () => {
   expect(component).toBeTruthy();
 });
```

* **data.service.spec.ts**

```
 it('should be created', () => {
   const service: DataService = TestBed.get(DataService);
   expect(service).toBeTruthy();
 });
```

* **rectangle.component.spec.ts**

```
 it('should create', () => {
   expect(component).toBeTruthy();
 });
```

## Saving the project and running the tests:

Karma will immediately reload and re-run all the tests when it detects changes saved to the project:

![](https://lh3.googleusercontent.com/21rkIB_yjsXUejOSyfbtoRSmaHst5I0dy7ujJQohv4qm757vemYJJ-62pIVQlBZC8zFBrTySjC51nRXFjdI_ipozndcuycpeH82KMtxcU1mdLOO-KZxviHzSNZW2-GIpd7Qtdc9W)

**As we can see from the results above, all our tests passed:**

For every component we tested if the component was being created, and it succeeded.

* AppComponent: we also test that it has a title “AgeRecognition”: 
` <title>AgeRecognition</title> `

* DetectComponent: we also test that the title is in h1 tag and is expected to be “Upload an Image for Face Detect”:
`<h1 id="main-title" class="intro">Upload an image to Face Detect</h1>`

* IdentifyComponent: we also test that the title is in h1 tag and is expected to be “Upload an image for Face Identify”
`<h1 id="main-title" class="intro">Upload an image to Face Identify</h1>`
