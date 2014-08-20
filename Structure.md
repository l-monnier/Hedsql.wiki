Hedsql has three core components: the data structure, the constructor, and the parser. On top of this connectors allow easy access to database.

# Data structure
Representation of SQL as a Hasquell data structure. The term SQL has to be understood here as a very generic one. The idea is to be able to accommodate the various databases such as MariaDB, SqLite and PostgreSQL. Therefore, from time to time, features outside of the SQL standard are implemented.

The data structure is the heart of Hasquell, any changes made there may impact the two other components which are the constructor and the parser.

# Constructor
Haskell data structures are pretty neat stuff, but they have not the most versatile and shorter syntax. So, instead of creating the queries using the data structure, the constructor provides functions to do this task in a much more flexible way through using functions and instances of classes.

The current implementation of the constructor is pretty flexible in the sense that it lets you use different data type to achieve the same result. For example all the following expressions are valid and will achieve the same result:

`select $ column "col1"`
`select "col1"`
`select [column "col1", column "col2"]`
`select ["col1", "col2"]`

However, we could imagine other implementations of the constructor enforcing more strongly type correctness.

# Parser

The parser converts the data structure to a SQL string. It is composed of a default implementation which aims to cover the common parts between the different database vendors. Then, for each vendor there are some specific implementations. For example:

`select currentDate`

will be converted that way for SqLite:

`SELECT Date('now')`

while for PostgreSQL it will lead to the following query:

`SELECT CURRENT_DATE`

# Connectors
Until now we see that Hedsql generates only SQL strings. It would be possible to use it on top of any database connection library but this would not be very handy.
This is the role of connectors to provide a way to connect by implementing instances of the ConnectionBridge. That way, Hedsql can be used with various connectivity libraries.