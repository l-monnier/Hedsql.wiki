# Improvements

* Better way to organize the parsers.

The data structure is being re-worked to use phantom type.
The driver (MariaDb, PostgreSQL, SqLite) is defined as the phantom type.

With this data-structure the parser class can detect which parser to use.
Instead of multi-parameters type classes, parsers are now defined as records types.

* Better constructors

In the next version, the association of the different parts of the SQL query will use lenses.
The syntax will change, so one can write the following:

`  select ["id", "name"]`
`& from "table1"`
`& where_ ("id" > (1::Int))`

Where "&" is the backward function application.

* Closer syntax

When a SQL keyword is also used in Haskell, it'll be followed by "_", so for example: "where_".
Functions part of the prelude will be overwritten, so one can write directly in the natural way ">", "<", etc.

# Next steps

* Finalization of the test suites.

* Add all the tests as examples in the wiki.

* Write a quick-start tutorial.