The easiest way to get started with Ragtime is via the Leiningen plugin.

Add it to your project file to get going:

```clojure
:plugins [[ragtime/ragtime.lein "0.3.7"]]
```

We'll be using the included ragtime.sql.files adapter to load our migration. This can be configured in your project file, along with the URL of the database the migrations will be applied to.

In this case, I've set the database to a local MySQL db called "example_db", which I'm accessing as the user "root".

```clojure
:dependencies [[ragtime/ragtime.sql.files "0.3.7"]]
:ragtime {:migrations ragtime.sql.files/migrations
          :database "jdbc:mysql://localhost:3306/example_db?user=root"}
```

The ragtime.sql.files library looks for SQL script files in the "migrations" directory, so we need to create that:

```bash
mkdir migrations
```

Next we need two SQL scripts; one to migrate the database schema, and the other to roll it back. These are applied in alphanumeric order, so it's a good idea to add the current date onto the front of the filename:

##### migrations/20120903221323-add-test-table.up.sql

```sql
CREATE TABLE test_table (id INT);
```

##### migrations/20120903221323-add-test-table.down.sql

```sql
DROP TABLE test_table;
```

Note: If you have comments in your SQL files, make sure you don't use unescaped single quotes. They will break the parser.

When these files are added, you can apply all unapplied migrations with:

```bash
lein ragtime migrate
```

And roll back the last migration with:

```bash
lein ragtime rollback
```