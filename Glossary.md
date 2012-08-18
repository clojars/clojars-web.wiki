<dl>
<dt><dfn>project</dfn>
<dd>Identified by a groupId and artifactId pair.
<dd><i>Examples: <a href="https://clojars.org/ring">ring</a>, <a href="https://cloajrs.org/ring/ring-core">ring/ring-core</a>, <a href="https://clojars.org/com.cemerick/friend">com.cemerick/friend</a></i>
<dd><i>Vernacular: jar (imprecise), library</i>

<dt><dfn>metaproject</dfn>
<dd>A larger than includes or depends on <a href="#subproject">subprojects</a>.  Sometimes has an empty <a href="#jar-file">jar file</a> or no jar file at all and just a pom.
<dd>Examples: <a href="https://clojars.org/ring">ring</a>

<dt><dfn>subproject</dfn>
<dd>A type of project that belongs to a larger metaproject.
<dd>Examples: `ring/ring-core`, `ring/ring-jetty-adapter`

<dt><dfn>artifact</dfn>
<dd>A release of a project. Not to be confused with "build artifact".
<dd>Examples: `org.clojure/clojure`, `ring`, `ring/ring-core`, `com.cemerick/friend`
<dd>Vernacular: jar (imprecise), library

</dl>