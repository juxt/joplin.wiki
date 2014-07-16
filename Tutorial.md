This page walks you through the [example]() project.

This project uses the joplin leiningen plugin to perform migrations and seeds. When using the plugin, databases, migrators and seeds are defined in the [project.clj]() file under the `joplin` key.

See the [concepts]() page for details on the `:migrators`, `:seeds`, `:databases` and `:environment` keys.

In this case we have a dev and production environments.

-- Review of the migrators and seed fucntions...
