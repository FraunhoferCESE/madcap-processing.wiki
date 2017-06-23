# Basics
> If ClassNotFoundException in Step 3, use mysql-connector-java-x.x.x.jar

 + Steps recreated from JOOQ tutorial "Jooq in 7 steps" (https://www.jooq.org/doc/3.9/manual/getting-started/tutorials/jooq-in-7-steps/jooq-in-7-steps-step1/)

  + Using open source edition
  + Update version to reflect the version you have. Update to latest if required.

# Creating the database schema
  1 JOOQ's code generator goes in the pom.xml as a plugin.
  2 Specify the JDBC URL with the database name.
  3 Specify the database name as the input schema.
  4 Specify the destination for the generated files.
  5 Run as maven build.

** **Note**: When a new table is added, pom.xml must be built compiled and executed first in order to generated the table and column reference.
