We can see a search query as a bunch of terms and operators, let's explore several ways to use our Lucene search engine:

### Available fields

The following fields (with examples) are searchable using the `field-name:search-term` syntax (without the field prefix, all fields are searched):

* `group-id` - [`group-id:com.cemerick`](https://clojars.org/search?q=group-id%3Acom.cemerick)
* `artifact-id` - [`artifact-id:clj*`](https://clojars.org/search?q=artifact-id%3Aclj*)
* `description` - the description pulled from the pom: [`description:useful`](https://clojars.org/search?q=description%3Auseful)
* `licenses` - a concatenation of any licenses listed in the pom: [`licenses:mit`](https://clojars.org/search?q=licenses%3Amit)
* `url` - the homepage listed in the pom: [`url:gitlab.com`](https://clojars.org/search?q=url%3Agitlab.com)
* `at` - the time the release was created. Times are best queried as ranges, either using the default Lucene syntax of specifying epoch times: [`at:[1515200516 TO 1515274516]`](https://clojars.org/search?q=at%3A%5B1515200516+TO+1515274516%5D) or as ISO-8601 datetime strings (a Clojars extension to Lucene's search syntax): [`at:[2017-12-24T00:00:00Z TO 2018-01-01T00:00:00Z]`](https://clojars.org/search?q=at%3A%5B2017-12-24T00%3A00%3A00Z+TO+2018-01-01T00%3A00%3A00Z%5D)

As a convenience, the search API will expand `foo/bar` to `((group-id:foo AND artifact-id:bar) OR "foo/bar"`. If you want to match `foo/bar` exactly, provide it as a quoted phrase (`"foo/bar"`).

### Terms
There are 2 types of terms:
- A `term` is a single word such as `oauth` or `sql`
- A `phrase` is just a bunch of words grouped by quotes, like `"sql builder"`

### Boolean operators
Terms can be combined with operators in order to build more complex queries (note that these **have** to be uppercase):
- `AND` matches both terms, i.e. `google AND oauth`
- `NOT` excludes the term after NOT, i.e. `auth NOT SNAPSHOT`
- `OR` matches if either of the terms is present, i.e. `ldap OR saml`

### Grouping
Parentheses can be used to form sub queries, i.e. `(ldap OR saml) AND ADFS`

### Wildcards
- `?` single character wildcard search for terms that matches with a single character replaced, i.e. `oauth?`
- `*` multiple character wildcard searches for 0 or more characters, i.e. `oauth*`

Do not use ? or * as the first character of a search

> **See also:** Lucene's own [Query Syntax Tutorial](http://www.lucenetutorial.com/lucene-query-syntax.html).
