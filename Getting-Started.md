The easiest way to get started with Ragtime is via the Leiningen plugin.

Add it to your project file to get going:

```clojure
:plugins [[ragtime/ragtime.lein "0.3.0-SNAPSHOT"]]
```

We'll be using the included ragtime.sql.files adapter to load our migration. This can be configured in your project file, along with the URL of the database the migrations will be applied to.

In this case, I've set the database to a local MySQL db called "example_db", which I'm accessing as the user "root".

```clojure
:ragtime {:migrations ragtime.sql.files/migrations
          :database "jdbc:mysql://localhost:3306/example_db?user=root"}
```

The ragtime.sql.files library looks for SQL script files in the "migrations" directory, so we need to create that:

```bash
mkdir migrations
```



