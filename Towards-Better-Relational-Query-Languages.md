_This is a draft of some documentation that should make it into Plisqin's docs..._

Relational databases are great, but SQL leaves me wanting a more powerful language. Libraries such as [Ecto](https://hexdocs.pm/ecto/Ecto.html), [Honey SQL](https://github.com/jkk/honeysql), and [Slick](http://slick.lightbend.com/) make significant semantic improvements over SQL, and yet I still felt the need to create Plisqin. Why? The honest answer is "because it was fun." But also, to the best of my knowledge, there is no other query language in which both
1. joins are values, and
2. aggregates are self-contained

If you know of such a language, please let me know.

# Joins Are Values
By now, almost everyone would agree that a general purpose programming language should have first-class functions. I believe that a query language should have first-class joins.

## Joins as return values
The benefit of returning a join is obvious - we don't have to repeat the details of the join to use it. Simply
```
(define (Department x)
  (cond
    [(Department? x) x]
    [(Course? x)
     (join d "Department"
           (join-on d".DepartmentId = "x".DepartmentId"))]))
```
Now we can write `(Department course)` and it will return a join (assuming `(Course? course)`, of course).

## Joins as argument values
Joins can also be passed into other procedures. Consider
```
(define (DepartmentName x)
  (cond
    [(Department? x) (scalar x".DepartmentName")]
    [else (DepartmentName (Department x))]))
```
Now we can say `(DepartmentName course)`, and if we follow the substitution model we will see:
```
(DepartmentName course)
; equals
(DepartmentName (Department course))
; equals
(scalar (Department course)
        ".DepartmentName")
; equals
(scalar (join d "Department" (join-on d".DepartmentId = "course".DepartmentId"))
        ".DepartmentName")
```
(Technically the last 2 steps are out of order, but the equivalence holds.)

The valid expression `(DepartmentName course)` is only possible because the join is a value.

# Aggregates are self-contained
Consider this SQL
```
select d.DepartmentName, max(Course.Credits) as MaxCourseCredits
from Department d
inner join Course on Course.DepartmentId = d.DepartmentId
group by d.DepartmentId, d.DepartmentName
```
If we look only at the expression `max(Course.Credits)` we do not really know what we are taking the maximum of. We have to continue reading the entire query to see that we are grouping by Department, and then we can understand `max(Course.Credits)` to mean "the maximum number of credits offered by any Course in the Department." This is not good. Whenever possible, we want to be able to look at an expression `e` and know what `e` means, without saying "it depends."

(If you are thinking "hang on, _group by_ is at least equally guilty here", I agree with you.)

In Plisqin, that query can be written as follows.
```
(from d "Department"
      (select (DepartmentName d))
      (select (max (Credits (Courses/grouped-by d)))" as MaxCourseCredits"))
```
Now our aggregate expression is `(max (Credits (Courses/grouped-by d)))`. Even though we skipped some definitions, this already reads pretty well: "the maximum of the credits of the Courses grouped by Department." The expression is self-contained; its meaning does not depend on external context. This is a big win for composability. We could even define a function `(MaxCourseCredits d)` to return that expression.

_OK, but how does it work?_ Good question. The short answer is that `(Courses/grouped-by d)` returns a **grouped join**. Plisqin recognizes grouped joins inside aggregates and does the right thing. The long answer is here: https://docs.racket-lang.org/plisqin/layer0.html#%28part._injections%29

(Note that Plisqin's implementation of self-contained aggregates relies on joins-as-values, but this does not have to be the case. See for example [Slick's implementation](http://slick.lightbend.com/doc/3.3.1/sql-to-slick.html#aggregations-max-etc.) or [HTSQL's implementation](http://htsql.org/doc/tutorial.html#relating-and-aggregating-data).)

# Great Power, Great Responsibility?
You might be thinking _Joins hiding inside scalars? That seems dangerous._ You're right - without any safeguards, you could easily write an unmaintainable mess of incorrect and inefficient queries. But even a simple coding standard can go a long way. One of my personal rules is that "scalars may not contain plural joins". For example, a function `(DepartmentName course)` is allowed because each Course has exactly one Department. A function `(CourseName department)` would not be allowed because joining from Department to Course is plural - it would increase the cardinality of the result set.

And of course, coding standards aren't the only way to increase safety. Especially so in Racket - you could use its great contract system, or you could even make your own language. Using Typed Racket might also possible.

There's a quote I would like to use here. I think it's from the Racket documentation, but I can't find it right now. So here's the gist... _It is generally good design to have the core essence of your language or library be powerful and unrestricted. Then you can add layers around it to tighten it up if you wish._ If you are designing a relational query language or library, consider 1) joins as values and 2) self-contained aggregates.

(Ironically, Plisqin is due for a major refactoring because I put too many restrictions into its core. Maybe it's one of those lessons you have to learn the hard way.)