AInt:
* Is an Interval 
* Form: _Interval(lb, ub)_

***
trait AList
* Represents the different Forms AList can have
* Forms:
  * ANil
  * ACons(head: AInt, tail: AList)
  * AMany(elem: AInt) = ANil ≀ ACons(e, Many(e))

*** 
trait AOption[+A]
* Usage: Exception Handling
* Forms:
  * ANone
  * ASome(_)
  * AMaybe(_) = = ANone ≀ ASome(_)

 