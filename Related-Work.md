## Plisqin
* Joins are values which can appear anywhere
* Aggregates recognize grouped joins (but don't demand them)
* Appendable queries
* Racket as the host language
* Schemaless first

Missing
* A type system (gradual please)
* Cardinality tracker

## Ecto (Elixir) https://hexdocs.pm/ecto/Ecto.html
* Appendable queries: https://hexdocs.pm/ecto/Ecto.Query.html#module-composition
* Schema not required (but seems strongly encouraged): https://hexdocs.pm/ecto/schemaless-queries.html#content
* Grouping and aggregates work like SQL: https://hexdocs.pm/ecto/Ecto.Query.html#group_by/3

## Korma (Clojure) https://github.com/korma/Korma (is http://www.sqlkorma.com/ gone for good?)
* Appendable queries

## Slick (Scala) http://slick.lightbend.com/
* Statically typed
* Aggregates work on collections: http://slick.lightbend.com/doc/3.3.1/sql-to-slick.html#aggregations-max-etc.
* Schema is required

## Rezoom.SQL (F#) https://rspeele.gitbooks.io/rezoom-sql/
* Statically typed
* Interesting take on hierarchies! https://rspeele.gitbooks.io/rezoom-sql/doc/Language/NavigationProperties.html

## HTSQL http://htsql.org/
* Aggregates work on collections http://htsql.org/doc/tutorial.html#relating-and-aggregating-data
