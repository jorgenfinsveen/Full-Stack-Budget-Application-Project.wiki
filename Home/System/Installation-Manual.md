---

## Getting Started
### Prerequisites

- [Java JDK 17](https://jdk.java.net/archive/)
- [Maven (4.0.0)](https://maven.apache.org/)
- [Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

### Installation

1. First step is to clone the repository, which can be done by executing the following command in the Terminal:

   ```sh
   git clone https://gitlab.stud.idi.ntnu.no/jorgenfinsveen/Budgeting-app.git
   ```

#### Back-end

1. Open a new Terminal window in the sub-directory of the cloned repository named _backend_

2. Package the Java application by executing the following command:

   ```sh
   mvn clean package
   ```

3. Start the back-end application by executing the following command:
   ```sh
   mvn spring-boot:run
   ```

4. The back-end application should now be running on [localhost:8090](http://localhost:8090)

5. When visiting the above URL in the web browser, the message "Error: Full authentication is required to access this resource" should appear


(0.) It is also possible to launch the back-end application by running the file named _BudgetApplication.jar_ located inside the backend directory by running the following command in the Terminal:
   ```sh
   java -jar BudgetApplication.jar
   ```

#### Front-end

1. Open a new Terminal window in the sub-directory of the cloned repository named _frontend_

2. Launch the front-end application by executing the following command:

   ```sh
   npm start
   ```

3. The front-end application should now be running on [localhost:3000](http://localhost:3000/)

4. When visiting the above URL in the web browser, the login-page for the application should appear.

5. User may create a new account, or they can sign it with a pre-made account with the following credentials:

  * Username: user
  * Password: user

<p align="right"><a href="#top">Back to top</a></p>
