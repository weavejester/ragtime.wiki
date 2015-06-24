## Databases

Ragtime needs an implementation of the `ragtime.core/Migratable` protocol to tell it how to migrate a particular database.

As an example, we'll create a Migratable in-memory database:

```clojure
(require '[ragtime.core :as ragtime])

(defrecord MemoryDatabase [data migrations]
  ragtime/Migratable
  (add-migration-id [_ id]
    (swap! migrations conj id))
  (remove-migration-id [_ id]
    (swap! migrations (partial filterv (complement #{id}))))
  (applied-migration-ids [_]
    (seq @migrations)))

(defn memory-database []
  (->MemoryDatabase (atom {}) (atom [])))
```

We can define an new instance of this database, and see that it is empty, and has no migrations:

```clojure
user=> (def db (memory-database))
#'user/db
user=> (-> db :data deref)
{}
user=> (ragtime/applied-migrations db)
nil
```

## Migrations

Migrations are maps that contain three keys:

* `:id` - a unique ID for the migration
* `:up` - a function that applies the migration to a database
* `:down` - a function that rolls back the migration in a database

Here's an example of one that modifies the `MemoryDatabase` defined earlier.

```clojure
(def add-foo
  {:id   "add-foo"
   :up   (fn [db] (swap! (:data db) assoc :foo 1))
   :down (fn [db] (swap! (:data db) dissoc :foo))})
```

You can apply a migration to a database using the `migrate` function:

```clojure
user=> (ragtime/migrate db add-foo)
["add-foo"]
user=> (ragtime/applied-migration-ids db)
("add-foo")
user=> (-> db :data deref)
{:foo 1}
```

And remove a migration using `rollback`:

```clojure
user=> (ragtime/migrate db add-foo)
[]
user=> (ragtime/applied-migration-ids db)
nil
user=> (-> db :data deref)
{}
```