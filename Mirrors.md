If [Clojars](http://clojars.org) goes down, you can still read from
the repo (but not deploy new artifacts) by using a mirror. See
[MIRRORS](https://github.com/clojars/clojars-web/blob/master/MIRRORS)
for a list of official public mirrors, then follow the directions
below for your particular build tool.

## Leiningen

add:

```clojure
:mirrors {#"clojars" {:name "clojars mirror"
                      :url "<mirror-url>"}}
```

to your `:user` profile in `~/.lein/profiles.clj`.

> **Note:** If that doesn't work (you still get errors about lein
> attempting to connect to clojars.org), it may be caused by an issue
> with your plugins or lein itself when trying to resolve plugins -
> we're trying to figure out the root cause now. Please file an
> [issue](https://github.com/clojars/clojars-web/issues) with the contents of your `~/.lein/profile.clj` and your
> `project.clj`, and try the following to see if they help:

> 1. Add the mirror specification directly to your `project.clj` instead
>    of to `~/.lein/profiles.clj`. The two should be equivalent, but
>    some users have reported that this helped.
> 2. Fully replace the `:repositories` for your project, setting the
>    clojars repo to the mirror:
>
>    ```clojure
>     :repositories ^:replace
>       [["central" {:url "http://repo1.maven.org/maven2" :snapshots false}]
>        ["clojars" {:url "<mirror-url>"}]]
>    ```
>
> If one of these does indeed work for you, please still file an issue so
> we can track down the root cause.
   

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
