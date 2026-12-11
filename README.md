Student MANAGEMENT SYSTEM - RUN IN ECLIPSE

Requirements:
- JDK 17
- Eclipse IDE for Enterprise Java and Web Developers
- Apache Tomcat 10.1
- MySQL Server and MySQL Workbench (or MySQL command line)
- Internet once, so Maven can download dependencies

1. Create the database:
   Open MySQL Workbench and run:
   CREATE DATABASE student_db;
   USE student_db;
   CREATE TABLE employees (
     id INT PRIMARY KEY AUTO_INCREMENT,
     name VARCHAR(100) NOT NULL,
     email VARCHAR(120) NOT NULL,
     department VARCHAR(80) NOT NULL,
     salary DECIMAL(10,2) NOT NULL
   );

2. Update database username/password in:
   src/main/java/com/student/util/DBConnection.java

3. Eclipse:
   File > Import > Maven > Existing Maven Projects.
   Select the extracted StudentSystem folder.
   Finish and wait for Maven dependencies to download.

4. Add Tomcat:
   Window > Show View > Servers.
   Click create new server > Apache > Tomcat v10.1.
   Browse to your extracted Tomcat 10.1 folder and Finish.

5. Right-click project > Maven > Update Project.
   Then right-click project > Run As > Run on Server.
   Select Tomcat 10.1 and Finish.

6. Open:
   http://localhost:8080/StudentManagementSystem/employees

Important:
- This project uses Jakarta Servlet 6 and Tomcat 10.1. Do not use Tomcat 9
  unless you change jakarta imports/dependencies to javax equivalents.
- The example uses a local development database. Change DB credentials to yours.
- If your MySQL password is blank, set PASSWORD = "".
