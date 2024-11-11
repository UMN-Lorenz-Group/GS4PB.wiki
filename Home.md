## Welcome to the GS4PB wiki!

### The GS4PB (Previously SOYGEN2) App implements a genomic selection pipeline designed by public soybean breeders in the US MidWest. The GS pipeline involves steps starting from data management to making selection decisions based on genome estimated breeding values. The steps in the pipeline are depicted in the schematic below. 

![PipelinePic_for_Wiki_V2](https://github.com/UMN-Lorenz-Group/GS4PB/assets/12753252/4d19f5ca-1443-461b-a837-78b9e813ae93)

### The recommended method to run the application is via the docker container 
#### 1) Install docker engine in your system and make sure that is running 
#### 2) docker pull ivanvishnu/soygen2:updated
#### 3) Run docker 
#### &nbsp; &nbsp; a) On gitbash: winpty docker run -d -p 3838:3838 ivanvishnu/soygen2:updated 
#### &nbsp; &nbsp;  b) On other systems: docker run -d -p 3838:3838 ivanvishnu/soygen2:updated 
#### 4) Access through the local link: http://localhost:3838/


### 

### II) To install and run the application in Rstudio, 
#### 1) git clone https://github.com/UMN-Lorenz-Group/GS4PB.git from git bash or terminal 
#### 2) Open App/app.R in Rstudio and run app 
#### 3) Follow the easy-to-follow instructions in the app and move through the tabs for sequential implementation of steps in the pipeline
