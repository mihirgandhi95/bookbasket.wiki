DATABASE SETUP:
How to Install JDK in windows: http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

How to setup JAVA_HOME in windows: https://www.mkyong.com/java/how-to-set-java_home-on-windows-10/

Install eclipse or any other similar IDE on your system. https://www.eclipse.org/downloads/

Open the project (Database Folder from Github) as Open projects from file system on eclipse.

We are using our AWS instance for Database and if needed to check you can change the application.properties file in the src/main/resources folder according to your needs

Change the files to spring.datasource.url=jdbc:mysql://localhost:"your port number"/testproject
spring.datasource.username="Your root username"
spring.datasource.password="Your password"
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.hibernate.naming-strategy=org.hibernate.cfg.ImprovedNamingStrategy
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
spring.datasource.testWhileIdle=true
spring.datasource.validationQuery=SELECT 1 .

This assumes you have created a new schema with the name testproject in MySQLWorkBench to test the project

Run the file Cs5200CourseManagerApplication.java in com.db.project folder in the eclipse project.

This will start the server on your local machine to be able to query the database at localhost:8080/


FRONT_END SETUP: 
Import the react project in your favorite editor. Navigate to that directory and run npm install and npm start.


