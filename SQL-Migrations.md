SQL migrations can be written in two ways. The first way is to create a `.edn` file that contains a map that has `:up` and `:down` keys. Both keys should contain an ordered collection of SQL statements.

For example, we might create a file `resources/migrations/001-create-foo.edn`:

```edn
{:up   ["CREATE TABLE foo (name VARCHAR(100))"
        "INSERT INTO foo VALUES ('alice'), ('bob')"]
 :down ["DROP TABLE "foo"]}
```