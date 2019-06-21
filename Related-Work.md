## Plisqin
* Joins are values which can appear anywhere
* Self-contained aggregates
* Appendable queries
* Racket as the host language
* Schemaless first

Missing
* Type system
* Cardinality tracker
* Null checking

## Ecto (Elixir)
https://hexdocs.pm/ecto/Ecto.html
* Appendable queries: https://hexdocs.pm/ecto/Ecto.Query.html#module-composition
* Schema not required (but seems strongly encouraged): https://hexdocs.pm/ecto/schemaless-queries.html#content
* Grouping and aggregates work like SQL: https://hexdocs.pm/ecto/Ecto.Query.html#group_by/3

## Korma (Clojure)
https://github.com/korma/Korma (is http://www.sqlkorma.com/ gone for good?)
* Appendable queries

## Honey SQL (Clojure)
https://github.com/jkk/honeysql
* Appendable queries
* Schemaless

## Slick (Scala)
http://slick.lightbend.com/
* Statically typed
* Self-contained aggregates: [http://slick.lightbend.com/doc/3.3.1/sql-to-slick.html#aggregations-max-etc.](http://slick.lightbend.com/doc/3.3.1/sql-to-slick.html#aggregations-max-etc.)
* Schema is required

## Rezoom.SQL (F#)
https://rspeele.gitbooks.io/rezoom-sql/
* Statically typed
* Interesting take on hierarchies! https://rspeele.gitbooks.io/rezoom-sql/doc/Language/NavigationProperties.html

## HTSQL
http://htsql.org/
* Self-contained aggregates: http://htsql.org/doc/tutorial.html#relating-and-aggregating-data
