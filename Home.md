# Spring Boot on Amazon Web Services (AWS) 
***
 
The goal of this project is teaching myself AWS and prepare for the AWS Certified Solutions Architect test while refreshing my development skills with Angular.js and Spring Boot.  I am using IntelliJ IDE as it is faster to assemble most of the work and aids my learning curve by catching some of my configuration errors.  I am following some of [Brians Java Blog](http://briansjavablog.blogspot.com/2016/05/spring-boot-angular-amazon-web-services.html).  I have changed some things from his original effort just to make my learning somewhat up-to-date using the latest artifacts and using a PostgreSQL database. 

## Changes from Original Code
***
Here are some of the changes I accomplished with the upgrade of artifacts and use of PostgreSQL.
*  pgAdmin III is not compatible with postgreSQL on AmazonAWS. I used RazorSQL
*  Presigned URL is good for only 7 days.  Changes were made to the FileArchiveService class.
*  Changed the annotations in the model classes to create a sequence
*  Change the application properties to include generating Hibernate DDL.   

