## Basics
Open source version of JOOQ library is used in this project to simplify MySQL communication. SQL commands are represented as methods which make it relatively easier to chain multiple SQL functions.
JOOQ setup tutorial is available [here](https://www.jooq.org/doc/3.9/manual/getting-started/tutorials/jooq-in-7-steps/jooq-in-7-steps-step1). 
>**NOTE:** Make sure the version number of the JOOQ's developer website matches the version number of the library used.

## Creating the database schema
JOOQ creates a database schema to map database tables, its columns, and other relational information. The current code is designed to generate the schema each time the code is built as a maven project.

### Steps to generate database schema 
  1. JOOQ's code generator is in the `pom.xml` as a plugin under a `<build/>` tag.
  2. Specify the JDBC URL with the name of the database.
  3. Specify the database name as the input schema.
  4. Specify the destination for the generated files. This is generally a new package in the project so that the generated classes can be accessed easily.
  5. Right click on `pom.xml` and run as maven build.

### Steps to generate reference to tables in database
  1. Use a `createTable()` method to create a table in the database. Specify the column names and constraints.
  2. Run `MainDatabaseClass` as Java application to execute `createTable()`. 
  2. Run `pom.xml` as "Maven build". Scroll through the output log and find a list of tables generated.
     If the table is not generated, `clean` the project and re-run.
  3. Refresh the project by selecting the project and pressing "F5" or the `Refresh` option from the right-click drop-down menu.
  4. The generated tables, schema, and the table records will appear in their respective packages. 
  5. Static import the table into the required class. 
