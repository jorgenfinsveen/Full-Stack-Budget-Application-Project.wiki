---
## Unit testing, Testing for Spring Boot Application with Hibernate

In the development process for the Spring Boot Application the group have taken JUnit tests, Postman and Hibernate to ensure that the application is functioning correctly as a whole and that all components are working together.

### JUnit test
One of the implementations of the testing process is JUnit testing that is a testing framework for Java that allows developers to write and run automated tests for their code. The group used JUnit tests to test the individual units of teh code, such as the classes and methods, to ensure that they work correctly. 

The reason the group is using JUnit tests is to catch bugs early in the development process by testing individual units of the code. This helps the group identify and fix issues before they become even bigger.

### Postman Test

For testing the APIs (Application Programming Interfaces) and Security with jwt the group used Postman test. The group used Postamn tests to test the APIs in different scenarios, so that the group could uncover potential bugs or vulerabilities that might not be evident in other types of testing. The security part of the application needed to be tested, and in this part the group used Postman, where the group sends requests with a valid JWT token to ensure that only authenticated users can access certain API endpoints, while unauthorized users are blocked.

Here is an example of a Postman Test below:

![image](uploads/887968bf455d59747cfd2deadbf5e96e/image.png)


### Hibernate

For testing the creation of the database the group used Hibernate that is a framework used for object-relational mapping (ORM) in Java. The group used hibernate to test the database connectivity and functionality in the Spring Boot Application. When using Hibernate the group could ensure that the database is properly configured, and that all the database operations are working as expected.