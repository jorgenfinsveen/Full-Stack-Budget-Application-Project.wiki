---
### Software Architecture

### Description

The model is intended to describe the main components in the software application. Our initial idea is to deliver the software as a server-client application, where the back-end is a Java application, and the front-end being a website based GUI. 

Front-end will be written using JavaScript/TypeScript with the React.js framework. When compiling this code, there will be generated HTML/CSS/Js files which can be hosted either on a public domain on the web, or through localhost.

Back-end will be a Java application using the Spring Boot framework. It will contain controllers for RESTful services (REST API), security measures such as JWT (JSON Web Token), and a database handler using JPA/JDBC. Communications between front-end and back-end will be through the HTTP protocol using REST API.

The database will be administrated by the back-end application using JPA/JDBC. The main database is planned to be a database hosted on a remote server through <a href="https://www.loopia.no/">Loopia</a> service provider. The DBMS will be MariaDB, which is also compatible with MySQL. The back-end application may have an internal database which it will only host locally. This database is for testing purposes, and is not related to the actual data which clients may provide when interacting with the application. The database will be implemented using the H2 Hibernate database delivered by Spring Boot.

![Software_Architecture](uploads/68aa73f3c1afed4dc2b7405b867aa696/Software_Architecture.png)

