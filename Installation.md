#  Requirements
IntellijUltimate makes life easier for embedded maven usage and launching app localy 
> Free with student license using your GES mail adress, visit http://jetbrains.com/

Maven ^3.6 
> Easily installable with Chocolatey

Java 17
> Downloadable from Intellij Ultimate

GitHub VCS 
> Collaborative work/reviews

### _Optional_

SonarQube https://www.sonarqube.org/downloads/ 
> Download free version, extract folder, run startSonar.bat in bin/{YourOs}/startSonar.bat)

# Instructions 

* Clone the repo in any directory
* Open the project with Intellij (community or ultimate)
* Run maven goal clean-install

![image](https://user-images.githubusercontent.com/39587466/216065724-ca7f2fd1-80dd-4b8e-951e-a4bb904fc3fb.png)
* Copy launch task settings (screenshot below)
* Run the application

! Database will be populated using data.sql as it is an embedded db

***

# Spring Application Config

![image](https://user-images.githubusercontent.com/39587466/197442048-8cddde36-1875-4d25-b88d-3f299ffe09f9.png)


# You can also run the jar with all it's dependencies. After clean install, at root folder, you'll find a "Target" directory, run 
"java -jar ./target/CleanCodeApp.jar" for local run.

# You can test the application using the azure app service on this link :

[CleanCodeSwagger](https://clean-code.azurewebsites.net/api/swagger-ui/)

# If you have sonar installed, create a project in it 

![image](https://user-images.githubusercontent.com/39587466/221401682-bb46c34e-e235-4b1d-bde8-bd685e4b7254.png)

* Once project created, add those settings to your root pom.xml

![image](https://user-images.githubusercontent.com/39587466/221401722-edcebbc7-957d-4573-9f5a-40983ce5d0de.png)

* You'll find the swagger ui at htt://localhost:8090/api/swagger-ui/, and the embedded db h2-console at htt://localhost:8090/api/h2-console/, we didn't put any special credentials (user is "sa")

* You can also test the applicatin on [Azure](https://clean-code.azurewebsites.net/api/swagger-ui/)

Additional possible settings 

![image](https://user-images.githubusercontent.com/39587466/221402003-e22e7be8-1ad3-4faf-92ba-391e5b02d62e.png)


* Run mvn clean install soner:sonar to launch the coverage report.

* Go to localhost:9000 (sonar local base url), you'll see the result of the sonar analysis. Code smells, coverage, security issues and so on.

![image](https://user-images.githubusercontent.com/39587466/221401883-1528a5cd-0d2f-4a7f-97e9-0b80e9d27d9b.png)


***

If you meet any issue while launching the project, try :
* To delete the .idea folder. Intellij might have issues with caching dependencies.
* To delete the package name of the failing class and recreate it using intellij assistant.

If none of those work, contact support @ sa.bennaceur@gmail.com