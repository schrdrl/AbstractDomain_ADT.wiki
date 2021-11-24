`widen`

Cases:
* ANil ∇ ANil = ANil
* ANil ∇ AMany(a) = AMany(a)
* ANil ∇ ACons(a,as) = AMany(a) ∇ as
* AMany(a) ∇ AMany(b) = AMany(a ∪ b)
* AMany(a) ∇ ACons(b,bs) = AMany(a ∪ b) ∇ bs
* ACons(a, as) ∇ ACons(b, bs) = ACons(a ∪ b, as ∇ bs)

Examples:
* ACons([1,1], ACons([2,2], ANil)) ∇ ANil = AMany([1,2])
* ANil ∇ AMany([2,8]) = AMany([2,8])
* AMany([2,8]) ∇ AMany([-1,5]) = AMany([-1,8])
* AMany([2,8]) ∇ ACons([1,1], ACons([2,2], ANil)) = AMany([1,8]) ∇ ACons([2,2], ANil)= AMany([1,8])
* ACons([1,1], ACons([2,2], ANil)) ∇ ACons([1,1], ACons([1,1], ACons([5,5],ANil)))
 = ACons([1,1], ACons([1,2], AMany([5,5])))



