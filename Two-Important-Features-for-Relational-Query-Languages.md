_This is a draft of some documentation that should make it into Plisqin's docs..._

To the best of my knowledge, there is no other query language in which
1. joins are values, and
2. aggregates are self-contained

(If you know of such a language, please let me know.)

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
(scalar (Department course)".DepartmentName")
; equals
(scalar (join d "Department" (join-on d".DepartmentId = "course".DepartmentId"))
        ".DepartmentName")
```
(Technically the last 2 steps are out of order, but the equivalence holds.)

The valid expression `(DepartmentName course)` is only possible because the join is a value.

# Aggregates are self-contained
TODO