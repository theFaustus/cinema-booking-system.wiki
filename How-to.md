## Getting Started
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites
This project was developed using: [Intellij IDEA](https://www.jetbrains.com/idea/) and [PostgreSQL 9.6 ORDBMS](https://www.postgresql.org/).

### Installing
1. Run [Intellij IDEA 2016 (Any other version)](https://www.jetbrains.com/idea/).
2. Open it and:
   1. File -> Project from existing sources.
   2. Browse to the location of extracted project.
   3. Choose Maven as an building tool.
   4. Click Finish.
3. Install [PostgreSQL 9.6 ORDBMS](https://www.postgresql.org/)
4. From PgAdmin start PostgreSQL 9.6 Server and create a database (righ click on Databases -> Create).
5. Before running application configure your application.properties file to set up your database:
   check your database name (PostgreSQL), replace the user name and secretKey of your database.
   For example:
      * Connection url for the database "cbs" on port 5432

      `spring.datasource.url=jdbc:postgresql://localhost:5432/cbs`

      `spring.datasource.driver-class-name=org.postgresql.Driver`

      * Username and password

      `spring.datasource.username = postgres`

      `spring.datasource.password = 123456`
6. Once you`re all set up, hit SHIFT + F10 or Run -> Run 'cbs-server'
7. Open your favourite web browser and type in address bar: http://localhost:8083/swagger-ui.html so you can see the available REST resources to test out, then using Postman or something similar send some requests.

## Deployment
1. Go to Intellij
	1. Open the terminal.
	2. Type in `mvn clean install`
	3. Check the location shown by maven where the .war file appeared.
