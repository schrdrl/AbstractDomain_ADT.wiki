`AInt`:
* Is an Interval 
* Form: _Interval(lb, ub)_

***
`trait AList`
* Usage: Represents the different Forms AList can have
* Forms:
  * ANil
  * ACons(head: AInt, tail: AList)
  * AMany(elem: AInt) = ANil ≀ ACons(e, Many(e))

*** 
`trait AOption[+A]`
* Usage: Exception Handling
* Forms:
  * ANone
  * ASome(_)
  * AMaybe(_) = ANone ≀ ASome(_)

***
`trait ABool`
* Usage: Representation of boolean values
* Forms:
  * ATrue
  * AFalse
  * AUnknown = ATrue ≀ AFalse

***
`union`
* symmetric operation
* returns a Set

Cases:
* ANil ∪ ANil = {ANil} 
* ANil ∪ AMany(a) = {AMany(a)}
* ANil ∪ ACons(a,as) = {AMany(a) ∪ as} or {ANil, ACons(a, as)}
* AMany(a) ∪ AMany(b) = {AMany(a ∪ b)}
* AMany(a) ∪ ACons(b,bs) = {AMany(a ∪ b) ∪ bs}
* ACons(a, as) ∪ ACons(b, bs) = {ACons(a ∪ b, as ∪ bs)}
 

***
`widen`
* not symmetric
   * depends on the order of the parameters
   * "temporal aspect" (e.g. loop)
* returns AList

Cases:
* ANil ∇ ANil = ANil
* ANil ∇ AMany(a) = AMany(a)
* AMany(a) ∇ ANil = AMany(a)
* ANil ∇ ACons(a,as) = AMany(a) ∇ as
* ACons(a,as) ∇ ANil = AMany(a) ∇ as
* AMany(a) ∇ AMany(b) = AMany(a ∪ b)
* AMany(a) ∇ ACons(b,bs) = AMany(a ∪ b) ∇ bs
* ACons(b,bs) ∇ AMany(a)= AMany(a ∪ b) ∇ bs
* ACons(a, as) ∇ ACons(b, bs) = ACons(a ∪ b, as ∇ bs)

***

`intersect`

***

`subset`

***
 