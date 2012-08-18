<dl>
<dt><dfn>(clojars) project</dfn>
<dd>Identified by a groupId and artifactId pair. Not be confused with "GitHub project".
<dd><i>Examples: <a href="https://clojars.org/ring">ring</a>, <a href="https://cloajrs.org/ring/ring-core">ring/ring-core</a>, <a href="https://clojars.org/com.cemerick/friend">com.cemerick/friend</a></i>
<dd><i>Vernacular: jar (imprecise), library</i>

<dt><dfn>metaproject</dfn>
<dd>A project than includes or depends on tightly related <a href="#subproject">subprojects</a>.  Sometimes has an empty <a href="#jar-file">jar file</a> or no jar file at all, just a <a href="#pom-file">pom file</a>.
<dd>Examples: <a href="https://clojars.org/ring">ring</a>
<dd>Vernacular: virtual artifact, metajar

<dt><dfn>subproject</dfn>
<dd>A type of project that belongs to a larger <a href="#metaproject">metaproject</a>.
<dd>Examples: `ring/ring-core`, `ring/ring-jetty-adapter`

<dt><dfn>artifact</dfn>
<dd>A <a href="#release">release</a> or point in time <a href="#snapshot">snapshot</a> of a <a href="#project">project</a>. Not to be confused with "build artifact".
<dd>Examples: `org.clojure/clojure`, `ring`, `ring/ring-core`, `com.cemerick/friend`
<dd>Vernacular: a push, an upload, a version

</dl>