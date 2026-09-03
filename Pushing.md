*Pushing* is the process of uploading a jar to the Clojars repository so that others can use it.

## leiningen

    lein deploy clojars

This will prompt you for your username and password. For your password, you will to use a [[Deploy Token|Deploy Tokens]]. It is also possible to have them read from an [encrypted file](https://github.com/technomancy/leiningen/blob/master/doc/DEPLOY.md#authentication).

## Clojure CLI

The Clojure CLI/tools.deps.alpha doesn't have a built-in deployment mechanism, but there some community projects that implement it. See [[Clojure-CLI-deps.edn]] for instructions. 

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
          <password>deploy-token</password>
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

## Deploy Tokens

See [[Deploy Tokens]].

## Validations

When you deploy to clojars, the deployment must pass a set of validations before being finalized to the repository. If any validations fail, the deployment will be rejected with an appropriate error message and nothing will be written to the repository. The following things are validated:

* A pom file was uploaded
* The pom parses successfully (is readable)
* The pom includes at least one license (see below)
* If this is a new project, the group is a [verified group](https://github.com/clojars/clojars-web/wiki/Verified-Group-Names)
* The group, name, and version are of a valid format
* The group, name, and version values in the pom match those in the url
* The group and name don't already exist on [Maven Central](https://search.maven.org/)
* This isn't a redeploy of a non-SNAPSHOT version 
* A jar was uploaded if the pom packaging is jar 
* The provided checksums match the artifacts
* If any signature is uploaded, then every artifact has a signature
* No dependencies have [unstable versions](https://github.com/clojars/clojars-web/wiki/Unstable-Dependency-Versions) (unless this release is a SNAPSHOT)

## Licenses

Clojars requires projects to include a license in the pom file. Clojars is a repository for open source software, and including the license in the pom allows consumers of your project to audit licensing with existing tooling.

The license block takes the form of (see the official [Maven documentation](https://maven.apache.org/pom.html#Licenses) for more details):

```xml
<licenses>
  <license>
    <name>Apache-2.0</name>
    <url>https://www.apache.org/licenses/LICENSE-2.0.txt</url>
  </license>
</licenses>
```

Note that if you use [`lein`](https://leiningen.org/) or [`deps-new`](https://github.com/seancorfield/deps-new), a pom with an appropriate license block will be generated for you by default.

If you are using [`clojure/tools.build`](https://clojure.org/guides/tools_build), the [`write-pom`](https://clojure.org/guides/tools_build#_source_library_jar_build) function can also generate a pom for you. See the [Clojure Guide](https://clojure-doc.org/articles/cookbooks/cli_build_projects/#the-generated-pomxml-file) for `tools.build` or [this example](https://github.com/seancorfield/next-jdbc/blob/2b7f25ac785a4d420136bcf0a15a18c30634bc16/build.clj#L35-L60) from [next-jdbc](https://github.com/seancorfield/next-jdbc).