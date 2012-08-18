TODO: create targets for links, finish definitions

<dl>
<dt><dfn>project (dependency management)</dfn>
<dd class="definition">A collection of <a href="http://clojure.org/namespaces">namespaces</a> and other <a href="#resource">resources</a> which together as a whole provide some useful functionality. <a href="https://en.wikipedia.org/wiki/Library_%28computing%29">Libraries</a> and <a href="https://en.wikipedia.org/wiki/Program_%28computing%29">programs</a> are types of projects. Most of the projects on Clojars are libraries.

<p>For the purposes of dependency resolution, projects can be identified using a <a href="#group-id">group id</a> and <a href="#artifact-id">artifact id</a> pair. Usually each project has one and only one <tt>project.clj</tt> and <tt>pom.xml</tt> file. There is often but not necessarily a one to one relationship between Clojars projects and <a href="#repository-(version-control)">GitHub repositories</a>.

<dd class="examples">Examples: <a href="https://clojars.org/ring">ring</a>, <a href="https://cloajrs.org/ring/ring-core">ring/ring-core</a>, <a href="https://clojars.org/com.cemerick/friend">com.cemerick/friend</a></i>
<dd class="vernacular">Vernacular: jar (imprecise), library, package, program, module, dependency</i>
<dd class="related">See also: <a href="#metaproject">metaproject</a>, <a href="#subproject">subproject</a>, <a href="#artifact">artifact</a></i>

<dt><dfn>metaproject</dfn>
<dd class="definition">A project that depends on tightly related <a href="#subproject">subprojects</a>.  Sometimes has an empty <a href="#jar-file">jar file</a> or no jar file at all, just a <a href="#pom-file">pom file</a> as convenient way to pull in multiple dependencies in one go.
<dd class="examples">Examples: <a href="https://clojars.org/ring">ring</a></i>
<dd class="synonyms">Synonyms: virtual project, multi-module project (maven), parent project</i>
<dd class="vernacular">Vernacular: metajar, naked pom</i>

<dt><dfn>subproject</dfn>
<dd>A type of project that belongs to a larger <a href="#metaproject">metaproject</a>.
<dd class="examples">Examples: <a href="https://clojars.org/ring-ring-core">ring/ring-core</a>, 
<a href="https://clojars.org/ring/ring-jetty-adapter">ring/ring-jetty-adapter</a></i>
<dd class="synonyms">Synonyms: module (maven)</i>

<dt><dfn>artifact</dfn>
<dd class="definition">A <a href="#release">release</a> or point in time <a href="#snapshot">snapshot</a> of a <a href="#project">project</a>. Not to be confused with <a href="#build-artifact">build artifact</a>.
<dd class="examples">Examples: [ring "1.1.2"], [ring/ring-core "1.1.2"], [com.cemerick/friend "0.0.1"]
<dd class="vernacular">Vernacular: a push, an upload, a version

<dt><dfn>artifact id</dfn>
<dd class="definition">A bare <a href="#project">project</a> name without the <a href="#group-id">group id</a>. Not strictly the name of an <a href="#artifact">artifact</a> or <a href="#build-artifact">build artifact</a>. An artifact id must be lowercase.
<dd class="examples">Examples: <tt>ring-core</tt>, <tt>ring-jetty-adapter</tt>, <tt>friend</tt>
<dd class="vernacular">Vernacular: jar name (imprecise)
<dd class="vernacular">See also: <a href="#coordinates">coordinates</a>

<dt><dfn>group</dfn>
<dd>A namespace for <a href="#project">projects</a> for access control or name collision prevention. Identified by a <a href="#group-id">group id</a>. For more details [[read the groups guide|Groups]].
<dd>Examples: <a href="https://clojars.org/groups/ring">ring</a>, <a href="https://clojars.org/groups/com.cemerick">com.cemerick</a>
<dd>See also: <a href="#canonical-group">canonical group</a>

<dt><dfn>group id</dfn>
<dd>The name of a <a href="group">group</a>. Group ids must be lowercase. Some repositories require group ids to be a reversed domain name, Clojars does not.
<dd>Examples: <tt>ring</tt>, <tt>com.cemerick</tt>
<dd>See also: <a href="#artifact id">artifact id</a>, <a href="#canonical-group">canonical group</a>

<dt><dfn>canonical group</dfn>
<dd>TODO

<dt><dfn>repository (dependency resolution)</dfn>
<dd>TODO
<dt><dfn>local repository (~/.m2)</dfn>
<dd>TODO
<dt><dfn>repository (version control)</dfn>
<dd>TODO
<dt><dfn>coordinates</dfn>
<dd>TODO
<dt><dfn>build artifact</dfn>
<dd>TODO
<dt><dfn>resource</dfn>
<dd>TODO

</dl>

