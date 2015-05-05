Here are a few examples of what is possible to do with Hedsql. Note that Hedsql has no options for pretty print so all the results are one (long!) liners (this shall change pretty soon!). For more clarity, the results of a given statement are displayed as if it was a pretty print. Also, they are displayed as if they where generated for PostgreSql.

Finally, if you want to reproduce those examples, you will need one more step than what is presented which is to use the 'parse' method.

So, for example with the "Select all" example, you will need to write the following code on top:

    parse selectAll

# SELECT statements

## Select all

    selectAll =
            select (//*)
        /++ from "films"

Result:

    SELECT * FROM "films"

# CREATE statements

## Basic

    createFilms = 
            createTable "films" cols
        where
            cols = [
                  column "code" /++ char 5
                , column "title" /++ varchar 40
                , column "did" /++ integer
                , column "date_prod" /++ date
                , column "kind" /++ varchar 10
                ]

Result:

    CREATE TABLE "films" (
        "code"        char(5),
        "title"       varchar(40),
        "did"         integer,
        "date_prod"   date,
        "kind"        varchar(10)
    )

## Check constraint on a column

```
createCheck =
    createTable "films" cols
    where
        cols = [
              column "code" /++ char 5
            , column "title" /++ varchar 40
            , column "did" /++ integer /++ checkConstraint
            , column "date_prod" /++ date
            , column "kind" /++ varchar 10
            ]
        checkConstraint =
            colConstraint "did check" $ check ("did" /> (100::Int))
```

Result:

```
CREATE TABLE "films" (
    "code"        char(5),
    "title"       varchar(40),
    "did"         integer CHECK ("did" > 100),
    "date_prod"   date,
    "kind"        varchar(10)
)
```

## Multi-checks

For this example, instead of re-writting the whole query, we use our first basic example of table creation with the "createFilms" function.

```
createMultiChecks =
    createFilms /++ con1
    where
        con1 =
            tableConstraint "multi-checks" $ checkT $ "did" /> (100::Int)
            `and`("title" /<> toValue "")
```
Result:

```
CREATE TABLE "films" (
    "code"        char(5),
    "title"       varchar(40),
    "did"         integer,
    "date_prod"   date,
    "kind"        varchar(10)
    CONSTRAINT "con1" CHECK ("did" > 100 AND "title" <> '')
)
```
## Primary key constraint

Note: the "False" value after the "primary" function indicates that their is no auto-increment.
Guess what, if this parameter is true, then it means that their is an auto-increment!
And what about PostgreSql which has not such option but use a special data type called "serial" instead?
Well, the integer is then considered as a serial and the output is serial so you don't need to worry about it.

```
createPrimaryKeyCol =
    createTable "films" cols
    where
        cols = [
              column "code" /++ char 5 /++ primary False
            , column "title" /++ varchar 40
            , column "did" /++ integer
            , column "date_prod" /++ date
            , column "kind" /++ varchar 10
            ]
```
Result:

```
CREATE TABLE "films" (
    "code"        char(5) PRIMARY KEY,
    "title"       varchar(40),
    "did"         integer,
    "date_prod"   date,
    "kind"        varchar(10)
) 
```

## Primary key constraint on two columns

```
createPrimaryKey =
    createTable "films" cols /++ constraints
    where
        cols = [
              column "code" /++ char 5
            , column "title" /++ varchar 40
            , column "did" /++ integer
            , column "date_prod" /++ date
            , column "kind" /++ varchar 10
            ]
        constraints = tableConstraint "code_title" $ primaryT ["code", "title"]
```

Result:

```
CREATE TABLE "films" (
    "code"        char(5),
    "title"       varchar(40),
    "did"         integer,
    "date_prod"   date,
    "kind"        varchar(10),
    CONSTRAINT code_title PRIMARY KEY("code", "title")
)
```

## Default value

```
createDefault =
    createTable "films" cols
    where
        cols = [
              column "code" /++ char 5
            , column "title" /++ varchar 40 /++ defaultValue (toValue "Luso Films")
            , column "did" /++ integer
            , column "date_prod" /++ date
            , column "kind" /++ varchar 10
            ]
```

Result:

```
CREATE TABLE "films" (
    "code"        char(5),
    "title"       varchar(40) DEFAULT 'Luso Films',
    "did"         integer,
    "date_prod"   date,
    "kind"        varchar(10)
```

## Not null constraint

```
createNotNull =
    createTable "films" cols
    where
        cols = [
              column "code" /++ char 5
            , column "title" /++ varchar 40 /++ notNull
            , column "did" /++ integer
            , column "date_prod" /++ date
            , column "kind" /++ varchar 10
            ]
```
Result:

```
CREATE TABLE "films" (
    "code"        char(5),
    "title"       varchar(40) NOT NULL,
    "did"         integer,
    "date_prod"   date,
    "kind"        varchar(10)
```

## Unique constraint

```
createUnique =
    createTable "films" cols
    where
        cols = [
              column "code" /++ char 5 /++ unique
            , column "title" /++ varchar 40
            , column "did" /++ integer
            , column "date_prod" /++ date
            , column "kind" /++ varchar 10
            ]
```

Result:

```
CREATE TABLE "films" (
    "code"        char(5) UNIQUE,
    "title"       varchar(40),
    "did"         integer,
    "date_prod"   date,
    "kind"        varchar(10)
```

## Unique constraint at the table level

```
createUniqueT driver = toSqlString driver $
    createTable "distributors" cols /++ [tableConstraint "" $ uniqueT [name]]
    where
        cols = [did, name]
        did = column "did" /++ integer
        name = column "name" /++ varchar 40
```

Result:

```
CREATE TABLE "distributors" (
    "did"     integer,
    "name"    varchar(40),
    UNIQUE("name")
```

## Foreign key

```
createForeignKey driver =
    createTable "weather" cols
    where
        cols = [
                  column "city" /++ varchar 80
              /++ foreignKey "cities" "city"
            , column "temp_lo" /++ integer
            , column "temp_hi" /++ integer
            , column "prcp" /++ integer
            , column "date" /++ date
            ]
```
Result:

```
CREATE TABLE weather (
    city      varchar(80) references cities(city),
    temp_lo   integer,
    temp_hi   integer,
    prcp      real,
    date      date
)
```