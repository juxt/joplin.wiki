To introduce a new database type into Joplin there are 2 interfaces you need to implement. This is typically done in a single `database.clj` file with a namespace prefix containing the name of the database, i.e. `joplin.cassandra.database`.

## The ragtime interface

The ragtime [Migratable protocol](https://github.com/weavejester/ragtime/blob/master/ragtime.core/src/ragtime/core.clj#L6) contains three functions signatures. Implementing them is usually straight forward, see the [joplin.cassandra](https://github.com/juxt/joplin/blob/master/joplin.cassandra/src/joplin/cassandra/database.clj#L29) project.

## The joplin interface

The joplin interface consist of 5 multi-methods, they all share the same signature `[target & args]` and dispatch on the `:type` key in the `:db` map in `target`.

The target map will consist of 3 keys; `:db, :migrator, :seed`. They are filled in by the joplin leiningen plugin or by the caller in joplin is used programatically.

- migrate-db
Migrate target database described by a joplin database map.

- rollback-db
Rollback target database described by a joplin database map N steps. N is an optional argument and if present should be the first in args.

- seed-db
Migrate target database described by a joplin database map.

- reset-db
Reset (re-migrate and seed) target database described by a joplin database map.

- create-migration
Create migrations file(s) for target database described by a joplin database map. The first argument must be the name of the migration to create"

There are various helper functions in joplin.core that should make writing them simple, see the [joplin.cassandra](https://github.com/juxt/joplin/blob/master/joplin.cassandra/src/joplin/cassandra/database.clj#L55) project.
