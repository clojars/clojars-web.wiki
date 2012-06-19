Clojars is a community maintained repository for open source Clojure libraries.

Our goal is to encourage authors to make their projects available in a fashion that [automation tools](http://leiningen.org/) can use by making it convenient enough that it's almost more work not to. :-)

## FAQ
### Who looks after it?

Clojars is voluntarily maintained by individual community members.  We're not backed by a company and nobody works on it full time.  If you'd like to get involved please join the [clojars-maintainers mailing list](https://groups.google.com/group/clojars-maintainers).  Discussions among maintainers also happen in the #leiningen channel on irc.freenode.org.

The caretakers of the clojars.org server are currently:

* [Alex Osborne](https://github.com/ato/) aka **ato** (creator)
* [Phil Hagelberg](https://github.com/technomancy) aka **technomancy**
* [Nelson Morris](https://github.com/xeqi) aka **xeqi**

### Can I run my own repository using clojars-web?

Certainly! [Some people do](http://conjars.org/).  If it's publicly accessible please be sure to change the about text, logo, site name and contact link though to prevent confusion.  You might also like to look at [Nexus](http://www.sonatype.org/nexus) or [Archiva](https://archiva.apache.org/).

### How does Clojars compare to [Central](http://www.sonatype.org/central)?

Central targets the broader JVM ecosystem and is stewarded by [Sonatype](http://sonatype.com/). It aggregates the repositories of large projects like Apache and Codehaus and Sonatype's OSSRH for smaller projects.  Central has [stricter quality standards](https://docs.sonatype.org/display/Repository/Central+Sync+Requirements) and a manual approval process. Central has a lot more infrastructure and resources.

Clojars is focused specifically on the Clojure community and is designed to have a low barrier to entry and lightweight, automated procedures.  It is voluntarily supported by individuals.

Clojars is not designed to replace or compete with Central.  I'd encourage companies, larger projects and anyone who wants to target the wider JVM ecosystem to upload to Central not Clojars.  The easiest way to do that is via [Sonatype's OSSRH](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide).

If you find the process of releasing to Central confusing and onerous, Clojars may be more to your taste.

### Can I mirror the Clojars repository?

For organisations that want an offline copy of artifacts try using a caching repository proxy like [Nexus](http://www.sonatype.org/nexus) or [Archiva](https://archiva.apache.org/).

If you'd like to contribute a public mirror for low-latency and durability reasons [send me an email](https://github.com/ato).  See also: [[Data]]