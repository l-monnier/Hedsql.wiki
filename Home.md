Hedsql is an EDSL (Embedded Domain-Specific Language) written in Haskell for SQL.
It allows to write SQL queries in Haskell such as:

`select "col1" /++ from "table1"`

which can then be translated to SQL:

`SELECT 'col1' FROM 'table1'`

The advantages of using such library rather than raw SQL can be:
* less mistakes as the type system will ensure that your query is somehow grammatically correct;
* easier composition: you can add or change parts of existing queries;
* more portability: Hedsql takes care to convert your query to the correct format for a specific vendor.

The specificities of Hesql compared to other parser libraries are the following ones:
* it aims to run for 3 different databases (MariaDB, PostgreSQL and SqLite);
* it privileges ease of use over type correctness;
* its goal is to cover most of SQL language.
