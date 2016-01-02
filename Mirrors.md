See [MIRRORS](https://github.com/clojars/clojars-web/blob/master/MIRRORS) for a list of official public mirrors.

## Leiningen

add:

```clojure
:mirrors {#"clojars" {:name "clojars mirror"
                      :url "<mirror-url>"}}
```

to your `:user` profile in `~/.lein/profiles.clj`.

## Boot

add:

```clojure
(merge-env!
  :mirrors {#"clojars" {:name "clojars mirror"
                        :url "<mirror-url>"}})
```

to your `~/.boot/profile.boot` script.

> **Note:** Boot does not currently support using mirrors for the initial downloading of its own
> dependencies (eg., the first time a new version of Boot is run).

## Maven

See https://maven.apache.org/guides/mini/guide-mirror-settings.html - just be sure to set the `<mirrorOf>` to the same id you are using for Clojars.