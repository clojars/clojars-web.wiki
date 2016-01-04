If [Clojars](http://clojars.org) goes down, you can still read from
the repo (but not deploy new artifacts) by using a mirror. See
[MIRRORS](https://github.com/clojars/clojars-web/blob/master/MIRRORS)
for a list of official public mirrors, then follow the directions
below for your particular build tool.

## Leiningen

{{TODO: add info about offline mode}}

There are two types of repositories in Leiningen:

* `:repositories` - used for project dependencies
* `:plugin-repositories` - used for plugins and their dependencies

For lein to work properly when clojars is down, you may need to set
both of these, possibly in different places.

You can replace the clojars repo system-wide by adding the following
to your `~/.lein/profiles.clj`:

```clojure
:user {:repositories ^:replace
         [["central" {:url "http://repo1.maven.org/maven2" :snapshots false}]
          ["clojars" {:url "<mirror-url>"}]]
       ;; other :user profile settings...
       }
```

You need the `^:replace` metadata is required to force lein to replace
the existing repo list, and since you are replacing the list, you have
to include the other default repo as well. If you have projects
that have custom repos added in `project.clj`, you will need to add
them to the above list (or merge the full list in to the
`:repositories` in your `project.clj`, and include the `^:replace`
metadata). Lein will complain about `:repositories` being in the
`:user` profile, but will still work.

If you need to use plugins outside of a project (this includes
templates to the `new` task), you'll need to put the following in
`~/.lein/profiles.clj`:

```clojure
:user {:plugin-repositories ^:replace
         [["central" {:url "http://repo1.maven.org/maven2" :snapshots false}]
          ["clojars" {:url "<mirror-url>"}]]
     ;; other :user profile settings...
     }
```

Due to [an issue with
Leiningen](https://github.com/technomancy/leiningen/issues/2059),
you'll also need to set the `:plugin-repositories` in your
`project.clj` if you have any project-level plugins.

If these steps don't work for you, Please file an
[issue](https://github.com/clojars/clojars-web/issues) with the
contents of your `~/.lein/profile.clj` and your `project.clj`, along
with the output of `lein version`.


## Boot

add the following to your `~/.boot/profile.boot`:

```clojure
(set-env!
  :repositories  
         [["central" {:url "http://repo1.maven.org/maven2" :snapshots false}]
          ["clojars" {:url "<mirror-url>"}]])
```

This will override the existing repo list, and since you are replacing
the list, you have to include the other default repo as well. If
you have projects that have custom repos added in `build.boot`, you
will need to add them to the above list (or set the full list in 
in your `build.boot`.

> **Note:** Boot does not currently support overriding repos for the 
> initial downloading of its own dependencies (eg., the first time a 
> new version of Boot is run).

If these steps don't work for you, Please file an
[issue](https://github.com/clojars/clojars-web/issues).

## Maven

Simply override the url for the clojars repository, either in your
`~/.m2/settings.xml` or the `pom.xml` of the project.
