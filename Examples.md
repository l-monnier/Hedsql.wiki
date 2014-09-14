Here are a few examples of what is possible to do with Hedsql. Not that Hedsql has no options for pretty print so all the results are one (long!) liners. However, for more clarity when presenting the results of a given statement, we display them as if it was a pretty print. Also, we made the choice to display them as if they where generated with the PostgreSql driver.

Finally, if you want to reproduce those examples, you will need one more step than what is presented using the "toString" method.

So, for example with the "Select all" example, you will need to write the following code on top:

    toSqlString PostgreSql $ selectAll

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

# Disclaimer
Those examples are directly inspired from the PostgreSQL documentation:
http://www.postgresql.org/docs/9.3/static/index.html

So, since it could be considered as a modification of this documentation, here is the legal notice they ask for in their copyright, enjoy :-)

"IN NO EVENT SHALL THE UNIVERSITY OF CALIFORNIA BE LIABLE TO ANY PARTY FOR DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, INCLUDING LOST PROFITS, ARISING OUT OF THE USE OF THIS SOFTWARE AND ITS DOCUMENTATION, EVEN IF THE UNIVERSITY OF CALIFORNIA HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

THE UNIVERSITY OF CALIFORNIA SPECIFICALLY DISCLAIMS ANY WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE SOFTWARE PROVIDED HEREUNDER IS ON AN "AS-IS" BASIS, AND THE UNIVERSITY OF CALIFORNIA HAS NO OBLIGATIONS TO PROVIDE MAINTENANCE, SUPPORT, UPDATES, ENHANCEMENTS, OR MODIFICATIONS."