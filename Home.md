Hesql is an EDSL (Embedded Domain-Specific Language) written in Haskell for SQL.
It allows to write SQL in Haskell such as:

`select "col1" /++ from "table1"`

which can then be translated to SQL:

`SELECT 'col1' FROM 'table1'`

The specificity of Hesql compared to other parser libraries are the following ones:
* it aims to run for 3 different databases (MariaDB, PostgreSQL and SqLite);
* it privileges ease of use over type correctness;
* its goal is to cover most of SQL language.
