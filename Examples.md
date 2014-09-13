# SELECT statements

## Select all

    selectAll =
            select (//*)
        /++ from "films"

Result (for PostgreSql):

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

# Disclaimer
Those examples are directly inspired from the PostgreSQL documentation:
http://www.postgresql.org/docs/9.3/static/index.html

So, since it could be considered as a modification of this documentation, here is the legal notice they ask for in their copyright, enjoy :-)

"IN NO EVENT SHALL THE UNIVERSITY OF CALIFORNIA BE LIABLE TO ANY PARTY FOR DIRECT, INDIRECT, SPECIAL, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, INCLUDING LOST PROFITS, ARISING OUT OF THE USE OF THIS SOFTWARE AND ITS DOCUMENTATION, EVEN IF THE UNIVERSITY OF CALIFORNIA HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

THE UNIVERSITY OF CALIFORNIA SPECIFICALLY DISCLAIMS ANY WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE SOFTWARE PROVIDED HEREUNDER IS ON AN "AS-IS" BASIS, AND THE UNIVERSITY OF CALIFORNIA HAS NO OBLIGATIONS TO PROVIDE MAINTENANCE, SUPPORT, UPDATES, ENHANCEMENTS, OR MODIFICATIONS."