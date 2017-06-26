## Basics
Open source version of JOOQ library is used in this project to simplify MySQL communication. SQL commands are represented as methods which make it relatively easier to chain multiple SQL functions.
JOOQ setup tutorial is available [here](https://www.jooq.org/doc/3.9/manual/getting-started/tutorials/jooq-in-7-steps/jooq-in-7-steps-step1). 
>**NOTE:** Make sure the version number of the JOOQ's developer website matches the version number used.

## Creating the database schema
JOOQ creates a database schema 
  1 JOOQ's code generator goes in the pom.xml as a plugin.
  2 Specify the JDBC URL with the database name.
  3 Specify the database name as the input schema.
  4 Specify the destination for the generated files.
  5 Run as maven build.

** **Note**: When a new table is added, pom.xml must be built, compiled, and executed first in order to generated the table and column reference.
