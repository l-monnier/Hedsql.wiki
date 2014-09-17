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

