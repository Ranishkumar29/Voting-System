# Voting System - Spring Boot, Thymeleaf

### It is SpringBoot Project with Thymeleaf Frontend. Build in Spring Tool Suite.
## It is a Voting Application. 

### Application Features:
- User can vote the Candidate.
- Admin has the permission to see the vote details.

### Technology used in this Project: 
- i) Thymeleaf,CSS : designing page layout. 
- ii) Java : all the logic has been written in java. 
- iii) MySQL: MySQL database has been used as database.
- iv) SpringSecurity: SpringSecurity has been used for authentication.
- v) Hibernate: Hibernate ORM is used.


### Software And Tools Required:
- Java JDK 8+ 
- Eclipse EE or Spring Tool Suite
- MySQL

### Steps To Import And Run The Project in Eclipse EE
- In Eclipse or Spring Tool Suite
- Click on File
- Select Import
- Select Projects from Git(with smart import) -> Next
- Select Clone URI -> Next
- After the new GitHub repository is created, paste its URL here.
  -> Next
-  Now in Local Destination

-  proceed -> Next

            Now only select VotingSystem
            -> Finish
   
-  If everything goes right Project will get successfully imported
-  Now wait for few seconds for getting things properly loaded

- Create the database and tables by running
  `src/main/resources/mysql-init.sql`
  in MySQL Workbench, or from the project directory with:

  ```cmd
  mysql -u root -p < src\main\resources\mysql-init.sql
  ```

- Copy `.env.example` to `.env` in the project directory and enter your MySQL
  username and password there. `.env` is ignored by Git and Spring Boot loads it
  at startup. The app connects to the local `zinterview` database and can create
  it automatically when the MySQL account has permission; Hibernate creates or
  updates the entity tables.
- To run without installing Maven globally, open PowerShell in the
  `VotingSystem` project folder and run:

  ```powershell
  .\mvnw.cmd spring-boot:run
  ```

- Open `http://localhost:8080` in your browser.
- Now try to run the project.

  ### If you are using Spring Tool Suite 
 -  Right Click On Project > Run As > Spring Boot App 
 -  Now in Browser Type Url: http://localhost:9002
 -  Note: In Url put Port according to your application.properties file.
 -  Application will get Open
   
 ### If you are using Eclipse EE
 - Open Project > open application.properties file >
 
  Now do some changes, Change port number according to your Tomcat Server
  and save the file. 
  
 - Right Click On Project > Run as > Spring Boot App
 - Now in Browser Type Url: http://localhost:9002
 -  Note: In Url put Port according to your application.properties file.
 -  Application will get Open.


### Some Screenshots of this Project:
![Home Page](a1.png)
==================================================================================================================================================================
![Register](a2.png)
==================================================================================================================================================================
![Signin](a3.png)
==================================================================================================================================================================
![User Page](a4.png)
==================================================================================================================================================================
![User Page](a5.png)
==================================================================================================================================================================
![User Page](a6.png)
==================================================================================================================================================================
![User Page](a7.png)
==================================================================================================================================================================
![Admin Dashboard](a8.png)
==================================================================================================================================================================
![About](a9.png)
==================================================================================================================================================================





