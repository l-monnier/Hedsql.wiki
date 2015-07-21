
# Imports

The first thing to decide is which database vendor you wish to use (MariaDB, PostgreSQL or SQLite).

Depending on your choice, you will need to perform the following imports:

MariaDB:

    import Database.Hedsql.MariaDB

PostrgeSQL:

    import Database.Hedsql.PostgreSQL

SQLite:

    import Database.Hedsql.SqLite

# First query

OK, let's start with a first basic query:

    myQuery :: Query [[Undefined]] a
    myQuery = do
        select (//*)
        from $ table "films"

The type of the query is a 'Query' query for any DB vendor (type a) returning multiple columns of 'Undefined' type.

Once we have a query, we need to generate a string using the parser of a specif vendor. Since the phantom type of our Select query is generic ("a") it can be potentially parsed by any driver as such:
    
    sqlString :: String
    sqlString = parse myQuery

Depending on the driver used, different strings will be generated:

PostgreSQL and SQLite:

    select * from "films"

MariaDB:

    select * from `films`

The things to note from this example:
* the do notation is used to compose the different clauses of the query. The "Query" type is actually a State monad;
* the from function takes as argument a table which is actually just one of the possible option (we'll see later what could be the other ones).

# Another query

For this query, we will use columns and table types. Also, we'll precise that it can be used for SQLite only.

    myQuery :: Query [[Int]] SqLite
    myQuery = do
            select [id', age]
            from films
            where_ $ age /+ intVal 20 `in_` subSelect
        where
            id' = col "id" integer
            age = col "age" integer 
            films = table "films"
            actor = table "actors"
            subSelect = do
                select age
                from actor

Then, once again we'll convert the query to a string:
    
    sqlString :: String
    sqlString = parse myQuery

The result string is then:

    SELECT "id", "age" FROM "films" WHERE "age" + 20 IN (SELECT "age" FROM "actors")

This example illustrated a few features:
* since "where" is a reserved word in Haskell, the WHERE clause function is "where_"
* mathematical signs are preceded by a "/". So "/+" for "+" in our case.
* as the type of myQuery is specific - SqLite - trying to parse it with another parser than the SqLite one would result in a compilation failure;
* if all columns returned by a SELECT have the same type, then the SELECT has a precise type (\[\[Int\]\] in this case);
* the type of the column "age" must match the one returned by the sub-query. Concretely, it means that "age" has type 'Int' and the sub-query has type Select a [Int]. If you would define age as:

    `age = col "age" $ varchar 256`

    Then this query would not compile anymore.

# Wrapper
It is sometimes useful to wrap the SQL type. The typical case is for using columns of heterogeneous types in a list. For this, you can use the 'wrap' function. For example:

    myQuery :: Query [[Undefined]] a
    myQuery = do
        select [wrap name, wrap age]
        from $ table "People"
        where
            name = col "name" $ varchar 256
            age = col "age" integer

# Functions not available for all vendors
Some functions are not available for all vendors. For example, SqLite does not support Lateral join. So, if you want to use it with MariaDB or PostgreSQL, you'll need to import the specific constructors. For example for PostgreSQL:

    import Database.Hedsql.Drivers.PostgreSQL.Constructor

When you're using such "non-universal" constructors, the types of your SQL queries cannot be generic.
So, the following would make GHC complain:

    fromLateral :: Select a [[Undefined]]
    fromLateral = do
            select (//*)
            from [tableRef $ table "foo", lateral (wrap subQuery) "s"]
        where
            subQuery = do
                select (//*)
                from "bar"

To make it work, if you're using PostgreSQL functions, you should have the following type:

    fromLateral :: Select [[Undefined]] PostgreSQL

# Extensions

We've seen a first way to write queries, but there's another one, which makes things much faster but leads to lesser type safety. To use it, you need to import the following module:

    import Database.Hedsql.Ext

Now, you can write queries directly using strings instead of defining tables and columns:

    myQuery :: Select [[Undefined]] a
    myQuery = do
        select ["firstName", "lastName"]
        from "People"
        where_ $ "age" /> genVal (18::Int)

## Pretty print
Outputs can be pretty printed using the 'parseP' function instead of 'parse'.

## Language pragmas

For ease of use of the extension, it is recommended to have the overloaded strings language extension deactivated.

# Examples

Many examples can be found in the Hedsql-test package.