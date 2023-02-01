#  Requirements
IntellijUltimate makes life easier for embedded maven usage and launching app localy 
> Free with student license using your GES mail adress, visit http://jetbrains.com/

Maven ^3.6 
> Easily installable with Chocolatey

Java 19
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

! Database will be populated using data.sql

***

# Spring Application Config

![image](https://user-images.githubusercontent.com/39587466/197442048-8cddde36-1875-4d25-b88d-3f299ffe09f9.png)


***

If you meet any issue while launching the project, try :
* To delete the .idea folder. Intellij might have issues with caching dependencies.
* To delete the package name of the failing class and recreate it using intellij assistant.

If none of those work, contact support @ sa.bennaceur@gmail.com