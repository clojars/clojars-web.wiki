*Pushing* is the process of uploading a jar to the Clojars repository so that others can use it.

## leiningen 2.0.0

    lein deploy clojars

This will prompt you for your username and password.  It is also possible to have them read from an [encrypted file](https://github.com/technomancy/leiningen/blob/master/doc/DEPLOY.md#authentication).

## leiningen 1.x

Add a deploy-repository for clojars to `~/.lein/init.clj`:

    (def settings
      {:deploy-repositories {"clojars-https" {:url "https://clojars.org/repo"
                                              :username "username"
                                              :password "password"}}})

Then you can deploy with

    lein deploy clojars-https

## Maven

Add clojars to the `pom.xml`:

    <distributionManagement>
      <repository>
        <id>clojars</id>
        <name>Clojars repository</name>
        <url>https://clojars.org/repo</url>
      </repository>
    </distributionManagement>

Add authentication info to `settings.xml`:

    <settings>
      <servers>
        <server>
          <id>clojars</id>
          <username>username</username>
          <password>password</password>
        </server>
      </servers>
    </settings>

Then you can deploy with

    mvn deploy

It is possible to have [encrypted credentials](http://maven.apache.org/guides/mini/guide-encryption.html).

## Boot 2.x

[Boot](http://boot-clj.com) has tasks defined in [bootlaces](https://github.com/adzerk/bootlaces) for this purpose.

    boot build-jar push-snapshot
    boot build-jar push-release

This will prompt you for your username and password, but you can specify it as environment variables too.
