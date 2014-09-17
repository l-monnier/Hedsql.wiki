# Language pragmas

For ease of use, it is recommended to have the overloaded string language extension deactivate.

To achieve this, you can use the following language pragma:

    {-# LANGUAGE NoOverloadedStrings-}

# Imports

The first thing to decide is which database vendor you wish to use (MariaDB, PostgreSQL or SQLite).

Depending on that, you will need to perform the following imports:

MariaDB:

PostrgeSQL:

SQLite:

# First query

OK, let's start with a first basic query:

    myQuery = select (//*) /++ from "films"

Once we have a query, we need to generate a string for it precising which driver we wish to use. For this example, we will use the PostgreSQL one:

    mySqlString = toSqlString PostgreSQL myQuery

mySqlString will be equal to the following string:

    select * from "films"

The things to note from this example:
* the (/++) function lets you assemble the different parts of your queries. We'll see later that it is actually much more general than that.
* the from function takes as argument the name of the table, which is actually just one of the possible option.

# Another completely different way to write a query

For this query, we will use columns and table types:

    myQuery =
            select [col1, col2]
        /++ from table1
        /++ w (col2 'like' "Haskell, a true story")
        where
            col1 =   column "id"
            col2 =   column "name"
            table1 = table "films"

Then, once again we'll convert the query to a string:

    myQueryString = toSqlString PostgreSql myQuery

The result string is then:

    select "id", "name" from "films" where "name" LIKE 'Haskell, a true story'

This example illustrated a few features:
* since "where" is a reserved word in Haskell, the WHERE clause function is "w"
