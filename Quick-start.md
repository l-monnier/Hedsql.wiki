# Language pragmas

For ease of use, it is recommended to have the overloaded strings language extension deactivate.

# Imports

The first thing to decide is which database vendor you wish to use (MariaDB, PostgreSQL or SQLite).

Depending on that, you will need to perform the following imports:

MariaDB:

    import Database.Hedsql.MariaDB

PostrgeSQL:

    import Database.Hedsql.PostgreSQL

SQLite:

    import Database.Hedsql.SqLite

# First query

OK, let's start with a first basic query:

    myQuery :: Select a
    myQuery = select (//*) /++ from "films"

Once we have a query, we need to generate a string for it using the parser of a specif vendor. Since the phantom type of our Select query is generic ("a") it can be potentially parsed by any driver as such:
    
    sqlString :: String
    sqlString = parse myQuery

Depending on the driver used, different strings will be generated:

PostgreSQL and SQLite:

    select * from "films"

MariaDB:

    select * from `films`

The things to note from this example:
* the (/++) function lets you assemble the different parts of your queries.
* the from function takes as argument the name of the table, which is actually just one of the possible option.

# Another completely different way to write a query

For this query, we will use columns and table types. Also, we'll precise that it can be used for SQLite only.

    myQuery :: Select SqLite
    myQuery =
            select [col1, col2]
        /++ from table1
        /++ where_ (col2 'like' "Haskell, a true story")
        where
            col1 =   column "id"
            col2 =   column "name"
            table1 = table "films"

Then, once again we'll convert the query to a string:
    
    sqlString :: String
    sqlString = parse myQuery

The result string is then:

    select "id", "name" from "films" where "name" LIKE 'Haskell, a true story'

This example illustrated a few features:
* since "where" is a reserved word in Haskell, the WHERE clause function is "where_"
* as the type of myQuery is specific - SqLite - trying to parse it with another parse than the SqLite one will result in a compilation failure.

# Functions not available for all vendors
Some functions are not available for all vendors. For example, SqLite does not support Lateral join. So, if you want to use it with MariaDB or PostgreSQL, you'll need to import the specific constructors. For example for PostgreSQL:

    [TODO]

When you're using such "non-universal" constructors, the types of your SQL queries cannot be generic.
So, the following would make GHC complain:

    fromLateral :: Select a
    fromLateral =
            select (//*)
        /++ from [toTableRef "foo", lateral subSelect "ss"]
        where
            subQuery = select (//*) /++ from "bar"

To make it work, if you are using PostgreSQL functions, you should have the following type:

    fromLateral :: Select PostgreSQL