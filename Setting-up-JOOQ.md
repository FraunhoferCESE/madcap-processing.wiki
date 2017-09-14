## Basics
Open source version of JOOQ library is used in this project to simplify MySQL communication. SQL commands are represented as methods which make it relatively easier to chain multiple SQL functions.
JOOQ setup tutorial is available [here](https://www.jooq.org/doc/3.9/manual/getting-started/tutorials/jooq-in-7-steps/jooq-in-7-steps-step1). 
>**NOTE:** Make sure the version number of the JOOQ's developer website matches the version number of the library used.

## Using JOOQ's code generator from Maven build

1. The code generator is a part of the `pom.xml`.
2. Add the three JOOQ open source maven dependencies (JOOQ, JOOQ-Meta, and JOOQ-Codegen).
3. Add and configure a logger of choice.
4. JOOQ's code generator is  a plugin under a '<build/>' tag.
 a. Specify the JDBC URL with the name of the database.
 b. Specify the database name as the input schema.
 c. Specify the destination for the generated files. This is generally a new package in the project so that the generated classes can be accessed easily.
5. Right click on pom.xml and run as maven build.

## Generating reference to tables in database
 By using the `<input_schema>` in the `pom.xml`, name the database schema.
  1. Use a `createTable()` method to create a table in the database. Specify the column names and constraints.
  2. Run `MainDatabaseClass` as Java application to execute `createTable()`. 
  2. Run `pom.xml` as "Maven build" to generate table references. Scroll through the output log and find a list of tables that were successfully generated.
     If the table is not generated, `clean` the project and re-run.
  3. Refresh the project by selecting the project and pressing "F5" or the `Refresh` option from the right-click drop-down menu.
  4. The generated tables, schema, and the table records will appear in their respective packages and can be found in the package explorer. The destination path is specified through the `pom.xml` under the `<target><packageNamge>` tags.
  5. Static import the table into the required class. 

## Known issues
 1. Eclipse might, at times, change the Java JDK compliance level to 1.5 in the build path. This leads to a "Must override a superclass method" error. 
 In the build path, change the JDK level to 1.8 to rectify the error. 