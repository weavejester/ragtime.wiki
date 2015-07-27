In Ragtime 0.5.0, migrations are now defined by the `Migration` protocol, and the `Migratable` protocol has been renamed to the `DataStore` protocol.

The `:database` option in the `ragtime.repl` namespace has been renamed to `:datastore` to reflect this change.