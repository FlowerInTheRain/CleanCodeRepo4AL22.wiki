# Shitpost purpose 

[DUDUDUDUEL](https://www.youtube.com/watch?v=4yGDHXN8xRs&ab_channel=Drututt)

# Educational Purpose

1.  Our aim was to create a multiple modules SpringBoot app using the strength of Maven to manage the dependencies, testing, code analysis and packaging of the app.

2. This app tries to implement as best as it can given the architecture the Clean Code principles using the Spring Framework, a Java Framework based on IOC and DIP patterns. Those principles include :

>* Hexagonal Architecture
>* SOLID concept
>* no external effect

3. Use the strength of Maven for building multimodule app and handling our modules as artifacts. Any module can be a dependency of any module.

Example : 
>* I have 2 projects
    >* CleanCode (the rest app). A multimodule app with a rest module, an impl.
>* A CleanCodeDB (the DB transaction manager app). A multimodule app with a rest module, an impl module, a client module that creates a client to call it's rest API) and a db impl module that does the transaction stuff.
>* If I want to use the client package of CleanCodeDB into CleanCode (because I don't want to pair my app with a client that doesn't get packaged with the APP it works with (dup issues if we set the client in the CleanCodeApp, if I create another toplevel app I'll need another client). 
>* All I need to do is to add it's dependency and it's version SNAPSHOT (or not SNAPSHOT if released) to use it.

# Project Specs 

> H2 Embedded DB. No need to setUp any file, connection to external DB. Just run the app and have fun.

> Agile Methodology, Sprint usage with Jira.

![image](https://user-images.githubusercontent.com/39587466/221402198-5b7c4626-4dc9-41e2-b2ba-4eca257fd889.png)


> Constant 80% Code Coverage minimum (UT done using JUNIT and Mockito).

> SwaggerUI / SwaggerDoc for simple API testing.

> PR / Pushes trigger a full build with a maven clean package test install

> Sonar analysis (code coverage, code smells, clarity) during builds

> PairProgramming

> Conception + Mutual review > Trial and Error