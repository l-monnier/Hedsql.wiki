Hedsql has three core components: the data structure, the constructor, and the parser. On top of this connection bridges allow easy access to database.

# Data structure
Representation of SQL as a Hasquell data structure. The term SQL has to be understood here as a very generic one. The idea is to be able to accommodate the various databases such as MariaDB, SqLite and PostgreSQL. Therefore, from time to time, features outside of the SQL standard are implemented.

The data structure is the heart of Hasquell, any changes made there may impact the two other components which are the constructor and the parser.

# Constructor
Haskell data structures are pretty neat stuff, but they have not the most versatile and shorter syntax. So, instead of creating the queries using the data structure, the constructor provides functions to do this task in a much more flexible way through using functions and instances of classes.

The current implementation of the constructor is pretty flexible in the sense that it lets you use different data type to achieve the same result. For example the two following expressions:

