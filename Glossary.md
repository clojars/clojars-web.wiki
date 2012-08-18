<dl>
<dt><dfn>project (dependency resolution)</dfn>
<dd>Identified by a groupId and artifactId pair. Usually one to one with a <tt>project.clj</tt> file. Not necessarily corresponding one to one with a <a href="#repository-(dependency-resolution)">GitHub project</a>.
<dd><i>Examples: <a href="https://clojars.org/ring">ring</a>, <a href="https://cloajrs.org/ring/ring-core">ring/ring-core</a>, <a href="https://clojars.org/com.cemerick/friend">com.cemerick/friend</a></i>
<dd><i>Vernacular: jar (imprecise), library</i>

<dt><dfn>metaproject</dfn>
<dd>A project that depends on tightly related <a href="#subproject">subprojects</a>.  Sometimes has an empty <a href="#jar-file">jar file</a> or no jar file at all, just a <a href="#pom-file">pom file</a>.
<dd><i>Examples: <a href="https://clojars.org/ring">ring</a></i>
<dd><i>Synonyms: virtual project, multi-module project (maven), parent project</i>
<dd><i>Vernacular: metajar, naked pom</i>

<dt><dfn>subproject</dfn>
<dd>A type of project that belongs to a larger <a href="#metaproject">metaproject</a>.
<dd><i>Examples: <a href="https://clojars.org/ring-ring-core">ring/ring-core</a>, 
<a href="https://clojars.org/ring/ring-jetty-adapter">ring/ring-jetty-adapter</a></i>
<dd><i>Synonyms: module (maven)</i>

<dt><dfn>artifact</dfn>
<dd>A <a href="#release">release</a> or point in time <a href="#snapshot">snapshot</a> of a <a href="#project">project</a>. Not to be confused with "build artifact".
<dd>Examples: [ring "1.1.2"], [ring/ring-core "1.1.2"], [com.cemerick/friend "0.0.1"]
<dd>Vernacular: a push, an upload, a version

<dt><dfn>artifact id</dfn>
<dd>A bare project name without the <a href="#group-id">group id</a>. Not to be confused with <a href="#artifact">artifact</a> or <a href="#build-artifact">build artifact</a>. An artifact id must be lowercase.
<dd>Examples: <tt>ring-core</tt>, <tt>ring-jetty-adapter</tt>, <tt>friend</tt>
<dd>Vernacular: jar name

<dt><dfn>group</dfn>
<dd>A namespace for <a href="#project">projects</a> for access control or name collision prevention. Identified by a <a href="#group-id">group id</a>.
<dd>Examples: <tt>ring</tt>, <tt>com.cemerick</tt>
<dd>See also: <a href="#canonical-group">canonical group</a>

<dt><dfn>group id</dfn>
<dd>The name of a <a href="group">group</a>. Group ids must be lowercase. Some repositories require group ids to be a reversed domain name, Clojars does not.
<dd>See also: <a href="#artifact id">artifact id</a>, <a href="#canonical-group">canonical group</a>

<dt><dfn>canonical group</dfn>
<dd>TODO

<dt><dfn>repository (dependency resolution)</dfn>
<dd>TODO
<dt><dfn>local repository (~/.m2)</dfn>
<dd>TODO
<dt><dfn>repository (version control)</dfn>
<dd>TODO
<dt><dfn>coordinates (dependency resolution)</dfn>
<dd>TODO
<dt><dfn>build artifact</dfn>
<dd>TODO
</dl>

